# Helm Practical Summary Repository – Step by Step

This canvas document is designed as a clean and simple Helm repository for revision. Each concept is summarized in plain language with minimal practical examples.

---

## 1. What is Helm?

Helm is the package manager for Kubernetes.

* A deployable package is called a **Chart**.
* An installed chart instance is called a **Release**.
* Templates inside charts generate Kubernetes YAML dynamically.

### Practical Comparison

Without Helm:
kubectl apply -f many-files/

With Helm:
helm install myapp ./chart

---

## 2. Core Helm Components

| Component   | Simple Meaning                  |
| ----------- | ------------------------------- |
| Chart.yaml  | Metadata about the chart        |
| values.yaml | Dynamic configuration           |
| templates/  | Kubernetes manifests with logic |
| repo        | Remote storage for charts       |

---

## 3. Chart.yaml Structure

Example:
name: user-api
version: 1.0.0
appVersion: 2.1.0

### Meaning

* **version**: chart package version
* **appVersion**: actual application version

---

## 4. Helm Conditions (`if`)

values.yaml:
ingress:
enabled: true

Template:
{{ if .Values.ingress.enabled }}

# render ingress

{{ end }}

### Idea

Toggle entire resources based on true/false values.

---

## 5. Helm Loops (`range`)

values.yaml:
ports:

* 80
* 443

Template:
{{ range .Values.ports }}

* port: {{ . }}
  {{ end }}

### Idea

Generate repeated YAML blocks automatically.

---

## 6. Context Switch (`with`)

values.yaml:
resources:
limits:
cpu: "500m"
memory: "512Mi"

Template:
{{ with .Values.resources.limits }}
limits:
cpu: {{ .cpu }}
memory: {{ .memory }}
{{ end }}

### Idea

`.` becomes the inner object to simplify access.

---

## 7. Named Templates

_helpers.tpl:
{{ define "app.labels" }}
app: demo
{{ end }}

Usage:
{{ include "app.labels" . | indent 4 }}

### Idea

Reusable logic and snippets across multiple templates.

---

## 8. Viewing Final Output

Always test your work using:
helm template .
This shows the exact Kubernetes YAML that Helm will deploy.

---

## 9. Basic Helm Commands

1. Create chart:
   helm create mychart

2. Add repository:
   helm repo add bitnami [https://charts.bitnami.com/bitnami](https://charts.bitnami.com/bitnami)

3. Install:
   helm install myapp ./mychart

4. Upgrade:
   helm upgrade myapp ./mychart

5. Rollback:
   helm rollback myapp 1

---

This document now represents a neat Helm summary repository with simple practical logic for beginners.
