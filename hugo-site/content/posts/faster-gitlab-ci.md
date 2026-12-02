---
title: "From 5 Hours to 38 Minutes: Replacing a Manual WAF Deployment with Ansible and GitLab CI"
slug: "faster-gitlab-ci"
date: 2024-04-09T00:00:00Z
draft: false
tags:
  - GitLab CI
  - CI/CD
  - Ansible
  - Nginx
  - Automation
categories:
  - CI/CD
---

Before I moved to platform work, I was on the L3 team for a Web Application Firewall platform: nginx plus a set of custom modules, running on a fleet of dedicated Linux servers and VMs in front of cloud provider clients' traffic, under a strict uptime SLA. Deploying a new build of those components used to mean an engineer, a runbook, and about five hours of undivided attention. Not five hours of a pipeline running in the background, five hours of a person actively driving it: SSH into a host, copy the new build over, check the config, restart nginx, watch the error log and the traffic graphs to see if it came up clean, then move on to the next host and do it again. It worked, in the sense that releases got out. It didn't scale, in the sense that every release depended on one person having a free afternoon and not losing their place halfway down the host list.

## Why That Stops Working

Module fixes and mitigation changes needed to ship more often, and a five-hour manual process gated by one person's calendar makes that structurally impossible, no matter how careful that person is. What actually happened in practice was releases getting bundled: instead of shipping a small change the day it was ready, changes queued up and went out together in one larger, riskier release to justify burning an afternoon on it. The manual process wasn't just slow, it was pushing the team toward bigger, scarier deploys on a platform that sits directly in the path of every client request, which is the opposite of what you want.

## Building the Pipeline, Not Speeding One Up

There was no existing CI/CD pipeline to optimize. The job was to take a process that lived in a runbook and a person's memory, and turn it into something that ran the same way every time whether or not that person was even online.

```yaml
stages: [build, staging, deploy, verify]

build:
  stage: build
  script: [./scripts/build.sh]
  artifacts:
    paths: [dist/]

staging:
  stage: staging
  script:
    - ansible-playbook -i inventories/staging deploy.yml -e build=$CI_COMMIT_SHORT_SHA
    - ./scripts/smoke-test.sh $STAGING_URL

deploy:
  stage: deploy
  script:
    - ansible-playbook -i inventories/production deploy.yml -e build=$CI_COMMIT_SHORT_SHA
  environment: production
  when: manual

verify:
  stage: verify
  script: [./scripts/smoke-test.sh $PROD_URL]
```

Every stage here replaced a step someone used to do by hand. `build` produced the nginx build and modules once, from git, instead of whatever happened to be on the engineer's machine that day. `staging` ran the exact same playbook against a staging inventory first, so a release reached production only after it had already deployed cleanly once. `deploy` stayed a deliberate button press, but pressing it no longer meant five hours of someone's attention. `verify` replaced someone eyeballing the logs for a minute and deciding it looked fine.

The playbook itself is where the hours went away. Instead of one host at a time by hand, Ansible rolls through the fleet in batches, so the rest of the platform keeps carrying traffic while each batch updates:

```yaml
- hosts: waf_nodes
  serial: "20%"
  max_fail_percentage: 0
  tasks:
    - name: Install the new nginx build and modules
      ansible.builtin.unarchive:
        src: "dist/waf-{{ build }}.tar.gz"
        dest: /opt/waf/releases/
    - name: Validate the configuration against the new build
      ansible.builtin.command: /opt/waf/releases/{{ build }}/sbin/nginx -t
      changed_when: false
    - name: Switch to the new release and restart
      ansible.builtin.file:
        src: "/opt/waf/releases/{{ build }}"
        dest: /opt/waf/current
        state: link
      notify: restart nginx
    - ansible.builtin.meta: flush_handlers
    - name: Wait for the node to serve traffic again
      ansible.builtin.uri:
        url: "http://{{ inventory_hostname }}/healthz"
      retries: 10
      delay: 3
```

## The Parts That Were Actually Scary to Automate

The easy 80% of this was mechanical: turn the runbook steps into tasks. The remaining 20% was the part that had been manual specifically because it was risky, and that's the part that mattered most to get right.

Configuration had drifted. During attacks, people tuned rate limits, mitigation rules, sysctl and conntrack limits directly on the boxes, which was the right call in the moment and left nobody fully sure afterward what the real values were on any given host. That all moved into Ansible templates in git, so the deployed configuration matches what's reviewed, not whatever a box happened to accumulate. Partial failures were the second problem: a manual run that broke on host twelve left the fleet split across two versions until someone noticed. `max_fail_percentage: 0` stops the rollout at the first failing batch instead of carrying on. And rollback, which used to mean "someone fixes it live," became its own pipeline job that points `current` back at the previous release on every host, so recovering from a bad release doesn't require the person who found the problem to also improvise a fix under pressure.

## Making Speed Safe

None of this is worth much if a 38-minute pipeline just ships broken modules to the whole fleet faster than a five-hour manual process did. Running `nginx -t` against the new build on every host before the switch, rolling in batches, health-checking each node before moving on, and smoke-testing both staging and production did more for confidence than the automation itself. That's the piece that made shipping a small fix the same day feel safe rather than reckless on a platform with a strict uptime SLA.

## Result

Five hours of one person's attention became 38 minutes of a pipeline rolling through the fleet unattended, and a release stopped being something you had to book an afternoon for.

## Lessons

- **The biggest CI/CD win often isn't making an existing pipeline faster, it's replacing a human runbook with one.** There was no pipeline to speed up here, only a process to automate.
- **Automating a manual process forces you to write down what actually happens**, and that surfaces gaps (drifted config, half-finished rollouts) the manual process had been quietly working around.
- **Removing the "who's available to deploy today" bottleneck did more for release cadence than raw speed.** Thirty-eight minutes matters, but not being gated on a specific person's calendar matters more.
- **Don't automate the happy path and leave the scary parts manual.** Config drift, partial failures, and rollback were exactly the parts worth the most effort to get right.
