**Define/Include:**

To copy a literal or a value ( which is produced by executing a block of code) at multiple places in templates.

**Define:**

To assign a value or a block of code to a variable/identity. Should be defined in **_helpers.tpl**

**Include:**

To specify a variable in templates where its value needs to be substitued.


Example:

**Define a variable with template file (_helpers.tpl):**

* A simple example:

```
{{- define "helmtest.name" -}}
{{- default .Chart.Name .Values.nameOverride | trunc 63 | trimSuffix "-" }}
{{- end }}
```

* Example-2: Define & Refer variables -

```

{{/*
Create a default fully qualified app name.
If there is a value defined for "fullnameOverride", the first 63 characters only are printed & 
added with a suffix "-", else it concatenates & prints ".Chart.name" & ".Values.nameOverride" 
If release name contains chart name it will be used as a full name.
We truncate at 63 chars because some Kubernetes name fields are limited to this (by the DNS naming spec).

*/}}

{{- define "helmtest.fullname" -}}
{{- if .Values.fullnameOverride }}
{{- .Values.fullnameOverride | trunc 63 | trimSuffix "-" }}
{{- else }}
{{- $name := default .Chart.Name .Values.nameOverride }}
{{- if contains $name .Release.Name }}
{{- .Release.Name | trunc 63 | trimSuffix "-" }}
{{- else }}
{{- printf "%s-%s" .Release.Name $name | trunc 63 | trimSuffix "-" }}
{{- end }}
{{- end }}
{{- end }}
```


* Referred the variable in deployment.yaml template as below:

**_name: {{ include "helmtest.fullname" . }}_**



Note:

Generally the template helper file does not have to be always "_helpers.tpl" only, it could be named differently also. (in that case, the file name should be specified through some Helm flags/options)
 
====