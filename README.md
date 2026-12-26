# CKA Practice Lab on Cisco dCloud

A lab for practicing the **CKA (Certified Kubernetes Administrator)** exam, with a web simulator that looks like the real exam. Everything happens in the browser: the question on the left and a `node-1` terminal on the right. You never need to log in to the nodes or to Ansible.

> **Kubernetes version:** v1.37.4 (cluster B starts on v1.37.3 on purpose, for the upgrade question).

---

## Contents

1. [How to get in](#1-how-to-get-in)
2. [The three portal pages](#2-the-three-portal-pages)
3. [How to run a mock exam](#3-how-to-run-a-mock-exam)
4. [What the lab includes](#4-what-the-lab-includes)
5. [What the lab does NOT include](#5-what-the-lab-does-not-include)
6. [Topology](#6-topology)
7. [For the lab administrator](#7-for-the-lab-administrator)
8. [Troubleshooting](#8-troubleshooting)

---

## 1. How to get in

### Requirements
- Access to the lab's dCloud session (the administrator shares it with you).
- **Cisco Secure Client** (AnyConnect) installed on your computer.
- A modern browser (Chrome, Edge, Firefox or Safari).

### Steps
1. In the dCloud session, open **Details → VPN Connection** (or the *Cisco Secure Client* node in the diagram) and copy the VPN host, username and password for **that session**.
2. Connect with Cisco Secure Client using those details.
3. Open either URL in your browser:

   ```
   https://198.18.130.10      (recommended, encrypted)
   http://198.18.130.10       (also works)
   ```

   The HTTPS certificate is **self-signed** (the IP is internal to the lab), so the first time the browser shows a warning. That is expected: choose *Advanced → Proceed to 198.18.130.10*. Traffic is also encrypted by the VPN.

4. Before you start, open **Lab status** and confirm everything is green.

> The VPN credentials change with every dCloud session. Never upload them to GitHub.

### What about SSH?
You don't need it to practice: the simulator's **Terminal** tab is already a `node-1` shell. If the administrator gave you access, you can also use `ssh <user>@198.18.130.10` while on the VPN.

### Users
| Where | User | How |
|---|---|---|
| `node-1` (base node, web terminal) | `cisco` | Already logged in through the **Terminal** tab |
| Every other VM | `kubestronaut` | From `node-1`, just run `ssh <node>` (e.g. `ssh ik8s-master-0`): no password. `sudo -i` needs no password either. |

The `cisco` user cannot log in with a password on the other VMs.

---

## 2. The three portal pages

| Page | URL | What it does |
|---|---|---|
| **Simulator** | `https://198.18.130.10/` | The question on the left; on the right, the **Terminal**, **Docs**, **Solution** and **Notes** tabs. At the top: time remaining (2 h, can be paused), **Flag** and question navigation. |
| **Answer sheet** | `https://198.18.130.10/hoja.html` | One ring per question showing progress (tasks done / total). **Check all** verifies in the lab what you have already solved. |
| **Lab status** | `https://198.18.130.10/estado.html` | Checks that the 11 VMs respond and that every environment is in its exam starting state. |

Simulator details:
- **Terminal:** a shell on `node-1` with `kubectl`, completion and the `k` alias. From there you run `ssh <node>` when a question asks for it, just like in the exam.
- **One-click copy:** click any highlighted `code` text (including the context and host boxes) to copy it, ready to paste in the terminal.
- **Docs:** the official Kubernetes documentation, embedded in the pane. Use the **Search the Kubernetes docs** box in the Docs toolbar: results open inside the same pane (typos are tolerated). The site's own search box cannot open results inside the simulator, so use the toolbar one. **⌂ Docs home** goes back to the start and **↗ Open in new tab** opens the docs in a separate tab.
- **Solution:** hidden; it only shows if you click *Show solution*.
- **Notes:** saved in your browser, per question.
- **Flag:** marks questions to come back to later.

---

## 3. How to run a mock exam

1. Check **Lab status**: everything green.
2. Open the **Simulator**. The clock starts at 2:00:00.
3. Every question starts with one or two blue boxes that tell you **where** to work. Click the command in each box to copy it, then paste it in the terminal:
   - **Set configuration context:** the cluster the question runs on, e.g. `kubectl config use-context k8s`.
   - **You must connect to the correct host:** the node you must log in to, e.g. `ssh ik8s-master-0` or `ssh wk8s-master-0`. You log in as `kubestronaut` with no password; use `sudo -i` if you need root.

   | Questions | Box |
   |---|---|
   | Most questions (cluster A) | `kubectl config use-context k8s` |
   | Cluster B (etcd, upgrade, NotReady nodes, static pods) | `use-context wk8s` / `mk8s` / `bk8s`, plus the node to `ssh` into |
   | Q19, Q50 (drain) | `use-context ek8s` |
   | Q53, Q60 | `use-context hk8s` |
   | Q61 | `use-context ok8s` |
   | Q18, Q52 (etcd snapshot) | `use-context wk8s` and `ssh wk8s-master-0` |
   | Q22 (kubeadm) | `ssh ik8s-master-0` and `ssh ik8s-node-0` |
   | Q69–Q83 | `ssh` to the real node: `k8s-master-0`, `wk8s-master-0` (Q79), `ik8s-master-0` (Q71), `mig8s-master-0` (Q81) or `cni8s-master-0` (Q74) |

   When you finish a task on another node, type `exit` to return to `node-1` before the next question.
4. Solve it in the terminal. When you finish one, use **Check this question** or the **Answer sheet**.
5. At the end, **Check all** gives you the overall result.

> Some questions (Q20, Q23 and Q65) break something in cluster B **when you open them**, because if the failure were there from the start it would affect the other questions. The simulator tells you when it prepares it.

---

## 4. What the lab includes

### kubeconfig contexts (on `node-1`)

| Context | Cluster |
|---|---|
| `k8s`, `ek8s`, `hk8s`, `ok8s` | Cluster A |
| `wk8s`, `mk8s`, `bk8s` | Cluster B |

### Environments

| Environment | VMs | Questions | Starting state |
|---|---|---|---|
| **A** – main cluster | `k8s-master-0`, `k8s-node-0`, `k8s-node-1` | Most of them (about 71) | Running, with add-ons and the objects each question needs |
| **B** – administration | `wk8s-master-0`, `wk8s-node-0`, `wk8s-node-1` | etcd backup/restore, upgrade, NotReady nodes, mariadb PV | Running on v1.37.3 |
| **C** – no cluster | `ik8s-master-0`, `ik8s-node-0` | `kubeadm init/join`, cri-dockerd | No cluster; kubeadm, Docker and `/etc/kubeadm.conf` installed |
| **D** – migration | `mig8s-master-0` (alias `cka000059`) | Q81 | The apiserver points to an external etcd that does not exist |
| **E** – no CNI | `cni8s-master-0` (alias `cka000054`) | Q74 | Single-node cluster, `NotReady` because it has no CNI |

### Cluster A add-ons
- **Calico** as the CNI (supports NetworkPolicy).
- **metrics-server** (`kubectl top` works).
- **ingress-nginx** listening on ports 80/443 of the workers (default class).
- **cert-manager**.
- **CSI hostpath** with the `csi-hostpath-sc` StorageClass (supports volume expansion).
- **local-path-provisioner** installed **without** a StorageClass (the question asks you to create it).
- **Argo CD CRDs**, and **Helm** on `node-1`.
- Worker `k8s-node-0` has the `disk=ssd` label.

### Seeded files and objects
- `/opt/KU*` directories on `node-1` for the answers that need them.
- `~/netpol/` with several sample NetworkPolicies (only one is correct).
- `~/mariadb-deployment.yaml` on cluster B.
- etcd certificates in `/opt/KUCM00302/` and `/opt/KUIN00601/`, and a previous snapshot in `/var/lib/backup/` (cluster B control plane).
- The cri-dockerd `.deb` in the home directory of `ik8s-master-0`.
- The namespaces, pods, deployments, PVs and PriorityClasses the questions mention.

### Names and aliases
Every VM resolves by name from `node-1` (`ssh k8s-node-1`, `ssh wk8s-master-0`…), and also by the aliases from the original exam questions (`cka0000xx`, `ek8s-node-1`, `mk8s-master-0`, `bk8s-node-0`, `base`…). In the simulator the questions already show the real node name instead of the `cka0000xx` exam hosts. `example.org` and `web.k8s.local` point to the cluster A ingress.

---

## 5. What the lab does NOT include

- **No answers are applied.** Everything starts as at the beginning of the exam; if something is "already solved", that is a lab bug: report it.
- **It is not the official exam** and does not use official Linux Foundation questions. It is practice material.
- **No unrestricted internet inside the simulator:** the Docs tab only shows the Kubernetes documentation.
- **No high availability**: each cluster has a single control plane.
- **No real LoadBalancer**: `LoadBalancer` Services stay `<pending>`; use NodePort or the ingress.
- **Progress is not kept between dCloud sessions** unless the administrator saves the session.
- **Automatic checks are a study aid**, not an official score: they verify the essentials of each task. Questions without checks show as *No automatic check*.
- **It is not multi-user**: everyone who logs in shares the same clusters. One person per session.

---

## 6. Topology

Network `198.18.128.0/18` · gateway and DNS `198.18.128.1`.

| VM | IP | vCPU / RAM | Role |
|---|---|---|---|
| `node-1` | 198.18.130.10 | 4 / 8 GB | Control: web portal, terminal, kubectl, Ansible |
| `k8s-master-0` | 198.18.130.11 | 2 / 4 GB | A – control plane |
| `k8s-node-0` | 198.18.130.12 | 2 / 4 GB | A – worker (`disk=ssd`) |
| `k8s-node-1` | 198.18.130.13 | 2 / 4 GB | A – worker |
| `wk8s-master-0` | 198.18.130.21 | 2 / 4 GB | B – control plane |
| `wk8s-node-0` | 198.18.130.22 | 2 / 2 GB | B – worker |
| `wk8s-node-1` | 198.18.130.23 | 2 / 2 GB | B – worker |
| `ik8s-master-0` | 198.18.130.31 | 2 / 3 GB | C – no cluster |
| `ik8s-node-0` | 198.18.130.32 | 2 / 3 GB | C – no cluster |
| `mig8s-master-0` | 198.18.130.41 | 2 / 4 GB | D – Q81 |
| `cni8s-master-0` | 198.18.130.51 | 2 / 4 GB | E – Q74 |

```
                 Internet
                    │
                 vPodGW (198.18.128.1)
                    │
  ┌──────────── Default Network 198.18.128.0/18 ────────────┐
  │                                                         │
  node-1 (.10)  ── portal https://198.18.130.10             │
  │                                                         │
  A: k8s-master-0 (.11)  k8s-node-0 (.12)  k8s-node-1 (.13) │
  B: wk8s-master-0 (.21) wk8s-node-0 (.22) wk8s-node-1 (.23)│
  C: ik8s-master-0 (.31) ik8s-node-0 (.32)                  │
  D: mig8s-master-0 (.41)    E: cni8s-master-0 (.51)        │
  └─────────────────────────────────────────────────────────┘
```

---

## 7. For the lab administrator

Everything is built with Ansible from `node-1` (`~/cka-lab/ansible`).

| Command | What it does |
|---|---|
| `ansible-playbook site.yml` | VM base setup, containerd, Kubernetes and the clusters |
| `ansible-playbook playbooks/addons-a.yml` | Cluster A add-ons |
| `ansible-playbook playbooks/seed.yml` | Seeds the questions' starting state |
| `ansible-playbook playbooks/portal.yml` | Web portal, terminal and nginx |
| `ansible-playbook reset.yml --limit cluster_a,control` | Reinstalls an environment (`cluster_a`, `cluster_b`, `env_c`, `env_d`, `env_e`) |
| `ansible-playbook playbooks/breaks.yml --tags q20` | Injects a question's failure by hand |

Recommendations:
- With everything installed and **nothing solved**, save the dCloud session (*Save*) so you keep a clean version.
- The dCloud Ubuntu template gives **every VM the same MAC**; each VM has a unique MAC set in netplan (`/etc/netplan/60-lab.yaml`). Do not delete that file.
- The web terminal gives a shell with `sudo` on `node-1`: share the lab only with people you trust.
- Never upload passwords, the session VPN details or SSH keys to GitHub.

---

## 8. Troubleshooting

| Symptom | What to do |
|---|---|
| `https://198.18.130.10` does not open | Check that the VPN is connected and the dCloud session is active. |
| The browser says "Your connection is not private" | It is the lab's self-signed certificate: *Advanced → Proceed*. |
| The terminal is blank | Reload the page; if it persists, tell the administrator (`ttyd` service). |
| **Lab status** shows something red before you start | Tell the administrator before practicing. |
| An "initial state" line turns red after you solve the question | That's expected: you fixed that failure. |
| `kubectl` talks to the wrong cluster | Switch to the context the question asks for (`kubectl config use-context …`). |
| You want to redo a question | Ask the administrator to run `reset.yml` for that environment. |
