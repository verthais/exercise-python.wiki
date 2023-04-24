
## Helm Repository management

### Add custom repository

```
helm repo add {alias} {http-path}
```

### Remove repository

```
helm repo remove {alias}
```

### Search Repo

## Helm Chart Menagement

### Install

```
helm install {deployment-name} {repo}/{chart-name}
```

### Uninstall

### Upgrade

### Rollback

## Create Helm Chart repo

```
helm create my-chart
```

## Validate befor deploying

### Linting

```
helm lint ./my-chart
```

### Validating Template

```
helm template ./my-chart --debug
```

### Dry Run

K8s performs the final validation of it's own yamls.

```
helm install my-app ./my-chart --dry-run
```

## Objects

Build-in are alwasy capital case. User defined follow any pattern.


| .Release   | .Chart      | .Capabilities | .Values |
|------------|-------------|---------------|-----------------|
| .Name      | .Name       | .KubeVersion  | .{user-definde} |
| .Namespace | .ApiVersion | .ApiVersions  | |
| .IsUpgrade | .Version    | .HelmVersion  | |
| .IsInstall | .Type       | .GitCommit    | |
| .Revision  | .Keywords   | .GitTreeState | |
| .Service   | .Home       | .GoVersion    | |

## Functions

example function call

```
name: {{ upper .Release.Name }}
```


```
name: {{ default "my-app" .Release.Name }}
```

## Pipelines

```
name: {{ .Release.Name | upper }}
```

```
name: {{ upper .Release.Name | quote | shuffle }}
```

## Automation

### Conditionals

The `{{-` will trim extra white space in output file.

```
{{- if .Values.orgLabel }}
  labels:
    org: {{ .Values.orgLabel }}
{{- else if eq .Values.orgLabel "hr" }} # ne, gt, lt, le, ge...
...
{{- else }}
...
{{- end }}
```

### Ranges

#### List

```
regions:
- ohio
- newyork
- ontario
- london
```

```
data:
 regions:
 {{- range .Values.regions }}
   - {{ . | quote }}
 {{- end }}
```

#### Dictionaries

```
  labels:                                                                                     
    tier: frontend                              
    type: web                                                                                 
    mode: proxy                                                                               
                
```

```
    {{- range $key, $val := $.Values.serviceAccount.labels }}
    {{ $key }}: {{ $val }}
    {{- end }}
```

## Scope

The `$` is hook to point the root scope

```
backgroupd: {{ .Values.app.ui.bg }}
```

```
{{- with .Values.app }}
  backgroupd: {{ .ui.bg }}
  {{- with .ui }}
  foreground: {{ .fg }}
  {{- end }}
  release: {{ $.Release.Name }}
{{- end}}
```

## Named Templates

```
{{- define "labels" }}
  app: my-app
{{- end }}
```

use

```
{{- template "labels" . }} #keeps the indentation however it's an action and cannot be piped to fuction
{{- include "labels" . | indent 2 }} # keeps the same indentation however output can be piped by functions 
{{- include "labels" . | indent 4 }}
```

## Hooks

pre-install  | install | post-install
pre-delete   | delete  | post-delete
pre-upgrade  | upgrade | post-upgrade
pre-rollback | rollback | post-rollback

```
  annotations:
    "helm.sh/hook": pre-upgrade
    "helm.sh/hook-weight": 5 # Lowest number goes first
    "helm.sh/hook-delete-policy": hook-succeeded
```

## Deploymen

### Packaging

```
helm package --sign --key "John Smith" --keyring ~/key.gpg ./my-chart
```

### Sign

```
gpg --quick-generate-key "John Smith"
# gpg --full-generate-key "John Smith"
```

### Uploading

```
```