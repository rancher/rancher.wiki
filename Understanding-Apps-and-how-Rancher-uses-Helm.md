## Goal
The goal of this write-up is to explain how rancher interfaces with helm through apps.

## How Helm values are configured
First, it is helpful to understand how helm configures values. This should be just enough helm knowledge to understand apps and is mostly reduces/paraphrases information found here: https://helm.sh/docs/helm/helm_install/

### Values.yaml
Helm charts contain a Values.yaml. This yaml defines fields that can be referenced from the chart. If a Values.yaml variable is reference within a chart, its default will be used unless it is otherwise set by the user. 

### Helm install that would use default values
`helm install redisexample ./redis`

There are two different ways of overwriting the default values of a Values.yaml variable. They can be used independently or together. The first one of the `--set` flags. There are also flags of the form `--set-type` where type is the variable type the operator would like to force.

### Helm install overriding variable with set
`helm install --set image.tag="v1.3-beta" redisexample ./redis`

The second way to override a default is by using an inputted values file. Not to be confused with the Values.yaml that accommodates the chart being installed.

`helm install -f customvalues.yaml redisexample ./redis`

## Rancher's App

First let's inspect the App spec struct defined in rancher/types:

type AppSpec struct {
	ProjectName         string            `json:"projectName,omitempty" norman:"type=reference[/v3/schemas/project]"`
	Description         string            `json:"description,omitempty"`
	TargetNamespace     string            `json:"targetNamespace,omitempty"`
	ExternalID          string            `json:"externalId,omitempty"`
	Files               map[string]string `json:"files,omitempty"`
	Answers             map[string]string `json:"answers,omitempty"`
	Wait                bool              `json:"wait,omitempty"`
	Timeout             int               `json:"timeout,omitempty" norman:"min=1,default=300"`
	AppRevisionName     string            `json:"appRevisionName,omitempty" norman:"type=reference[/v3/project/schemas/apprevision]"`
	Prune               bool              `json:"prune,omitempty"`
	MultiClusterAppName string            `json:"multiClusterAppName,omitempty" norman:"type=reference[/v3/schemas/multiclusterapp]"`
	ValuesYaml          string            `json:"valuesYaml,omitempty"`
}
