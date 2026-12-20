Here are **4 easy, common, and realistic production examples** you can share in an interview. Each one addresses a classic problem that happens when application teams deploy or upgrade on OpenShift, and highlights your role as the platform engineer solving it.

---

### **Example 1: Fixing HTTP 502 Errors During Rolling Updates (Traffic Loss)**

* **The Problem**: During an application deployment, users reported intermittent **HTTP 502 Bad Gateway errors** for a few seconds, even though the team had 3 replicas and was using a `RollingUpdate` strategy.
* **The Root Cause**: 
  1. The **Readiness Probe** was pointing to a simple port check instead of the app's health endpoint (`/health`), so OpenShift sent traffic before the app had finished warming up its database connection pools.
  2. When old pods were terminated, they shut down immediately on receiving `SIGTERM` before the OpenShift Ingress router could remove their IPs from the active endpoints list.
* **How I Helped Them**:
  1. Updated the `readinessProbe` to target the true application health check URL.
  2. Added a **`preStop` lifecycle hook** with `sleep 10`:
     ```yaml
     lifecycle:
       preStop:
         exec:
           command: ["/bin/sh", "-c", "sleep 10"]
     ```
     This gave the Ingress router 10 seconds to drain traffic from the terminating pod before the process shut down.
* **The Result**: Zero dropped requests or 502 errors during subsequent deployments.

---

### **Example 2: Resolving `OOMKilled` (Exit Code 137) After a Framework Upgrade**

* **The Problem**: The team upgraded their application from Java 11 to Java 17 and Spring Boot 3. Under load testing in staging, pods crashed repeatedly with **`OOMKilled` (Exit Code 137)**.
* **The Root Cause**: 
  * Running `oc describe pod` showed `Reason: OOMKilled`. 
  * The team had hardcoded their container memory limit to `1Gi` and the JVM heap (`-Xmx`) to `800Mi`, leaving only 200 MB for Java metaspace, thread stacks, and garbage collection, which the new framework exceeded.
* **How I Helped Them**:
  1. Replaced hardcoded `-Xmx` flags with container-aware JVM settings:
     ```text
     -XX:MaxRAMPercentage=70.0
     ```
  2. Adjusted their deployment requests and limits to `1.5Gi` request and `2Gi` limit based on actual usage metrics in Prometheus.
* **The Result**: Memory stabilized at 1.2 GB under peak load, and pod crashes stopped completely.

---

### **Example 3: Pods Stuck in `CrashLoopBackOff` Due to Security Context Constraints (SCC)**

* **The Problem**: After rebuilding an application image on a new base image, pods failed to start and stayed stuck in **`CrashLoopBackOff`** or `CreateContainerConfigError`.
* **The Root Cause**: 
  * Checking `oc logs` showed `Permission denied: /var/log/app.log` or `cannot bind to port 80`.
  * The developer had changed their Dockerfile to run as `USER root` or write to a root-owned directory. OpenShift strictly enforces the **`restricted-v2` SCC**, which automatically assigns an arbitrary high UID and blocks containers from running as root.
* **How I Helped Them**:
  1. Explained OpenShift's non-root security model to the developers.
  2. Helped them adjust their Dockerfile:
     * Changed the listening port from privileged port `80` to unprivileged port `8080`.
     * Fixed directory permissions by assigning group ownership to `root` (`chgrp -R 0 /app && chmod -R g=u /app`), following the standard OpenShift container guideline so any arbitrary UID can write to it.
* **The Result**: The container ran securely under the default `restricted-v2` SCC without needing any privileged cluster permissions.

---

### **Example 4: Pods Stuck in `Pending` Due to Insufficient Node Resources**

* **The Problem**: During an application release in a QA/UAT namespace, the new replica set scaled up, but all new pods were stuck indefinitely in **`Pending`** status.
* **The Root Cause**: 
  * Running `oc describe pod` showed the scheduling failure: `0/6 nodes available: Insufficient cpu, Insufficient memory`.
  * The development team had copied over production sizing (`requests.cpu: 4`, `requests.memory: 16Gi`) into their non-production deployment template, causing the cluster scheduler to reject the pods because no single worker node had that much unreserved capacity available.
* **How I Helped Them**:
  1. Used `oc adm top pods` and Grafana dashboards to review the application's actual historical resource consumption in lower environments (which only required 0.5 CPU and 2 GB RAM).
  2. Helped them create separate **Kustomize environment overlays** (`dev`, `stage`, `prod`) so development deployments requested realistic resources (`cpu: 500m`, `memory: 2Gi`), while reserving larger allocations strictly for production.
* **The Result**: Pods were scheduled and running within seconds, and the team adopted automated resource right-sizing across all environments.

---

### **Summary of Why These 4 Work Well in an Interview**

| Example | Topic Area | Demonstrates Knowledge Of |
| :--- | :--- | :--- |
| **1. 502 Errors** | Ingress & Networking | Readiness probes, graceful termination, `preStop` hooks |
| **2. OOMKilled** | Compute & Runtime | Container cgroup memory limits, JVM container awareness |
| **3. Permission Denied** | Security | OpenShift Security Context Constraints (SCC), non-root execution |
| **4. Pods Pending** | Scheduling & Capacity | Kube-scheduler logic, requests vs. limits, Kustomize overlays |
