# Kubernetes Hands-On Tasks & Chapter-Wise Lab Guide

Welcome to the **Kubernetes Hands-On Practice Repository**! This repository is structured chapter-by-chapter to help students learn Kubernetes practically from scratch—covering **Pods**, **Namespaces**, **Deployments**, and **Labels & Selectors** through both imperative `kubectl` commands and declarative YAML manifests.

---

## How to Use This Repository

Every chapter is divided into **two sections**:

1. **Part 1 — Concept & Guided Walkthrough (With Commands & YAML):**
   - Learn how each Kubernetes resource works.
   - Run the provided `kubectl` commands and apply YAML manifests step by step on your terminal.
   - Complete the guided lab exercise at the end of Part 1 to build muscle memory.
2. **Part 2 — Final Assessment Tasks (No Help / No Hints):**
   - Located at the end of every chapter.
   - Contains practical, real-world tasks with **zero hints, zero flags, and zero sample commands/YAML**.
   - Solve every task independently and record the commands, manifests, and outputs as instructed by your trainer.

---

## Prerequisites

Before starting Chapter 01, ensure you have:

- A running Kubernetes cluster — such as **Minikube**, **Kind**, **Docker Desktop Kubernetes**, **K3s**, or a cloud/kubeadm cluster (`kubectl cluster-info`)
- **kubectl** CLI installed and connected to your cluster (`kubectl version --client` and `kubectl get nodes`)
- Terminal / Linux or macOS CLI access with a text editor (`vim`, `nano`, or VS Code)

---

## Chapters Overview

| Chapter | Topic | File | Key Skills Covered |
| :--- | :--- | :--- | :--- |
| **Chapter 01** | Kubernetes Pods | [chapter-01-pods.md](./chapter-01-pods.md) | `kubectl run`, YAML manifests, `--dry-run=client -o yaml`, `get`, `describe`, `logs`, `exec`, `port-forward`, multi-container pods, `delete` |
| **Chapter 02** | Kubernetes Namespaces | [chapter-02-namespaces.md](./chapter-02-namespaces.md) | `create namespace`, namespace YAML, `-n`, `-A`, kubeconfig context switching, cross-namespace DNS, resource isolation & cleanup |
| **Chapter 03** | Kubernetes Deployments | [chapter-03-deployments.md](./chapter-03-deployments.md) | `create deployment`, `apps/v1` YAML, ReplicaSets, self-healing, `scale`, rolling updates (`set image`), `rollout status/history/undo` |
| **Chapter 04** | Labels & Selectors | [chapter-04-labels-and-selectors.md](./chapter-04-labels-and-selectors.md) | `--labels`, `--show-labels`, `-L`, `kubectl label`, `--overwrite`, label removal (`key-`), equality & set-based selectors (`-l`), `matchLabels` & `matchExpressions` |

---

## Submission Guidelines for Students

1. Fork or clone this repository (or create your own solution repository as instructed).
2. Complete **Part 1 (Guided Walkthrough)** of a chapter first by running every command and inspecting the cluster behavior.
3. Solve all **Part 2 (Final Assessment Tasks)** at the bottom of that chapter without looking up pre-written solutions.
4. Save your custom YAML files, exact `kubectl` commands, and verification outputs before moving to the next chapter.
5. Clean up all Pods, Deployments, and custom Namespaces at the end of each chapter so your cluster stays clean.
