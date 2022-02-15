**Define/Include:**

To copy a block of text/code which needs to be duplicated at multiple place

**Define:**

To assign a block of text to a variable/identity. Should be defined in **_helpers.tpl**

**Include:**

To be used in templates wherever  you need to include the block of text defined.


Example:

Define a variable with template file (_helpers.tpl):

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

**name: {{ include "helmtest.fullname" . }}**

====