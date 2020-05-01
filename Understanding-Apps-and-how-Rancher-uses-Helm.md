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

## How Rancher uses helm

Rancher introduces a additional concept to our charts- the Questions.yaml. The Questions.yaml has three main fields that can be used or not used in any combination:
1. `rancher_min_version`
2. `rancher_max_version`
3. `questions`

1 and 2 are the rancher versions that the chart is constrained to.
3 contains something similar to values, except each value is accompanied by a question and can have sub-questions.

### Rancher's App

First let's inspect the App spec struct defined in rancher/types. The App Spec contains the following fields:

    type AppSpec struct {
        ProjectName         string
        Description         string
        TargetNamespace     string
        ExternalID          string
        Files               map[string]string
        Answers             map[string]string
        Wait                bool
        Timeout             int
        AppRevisionName     string
        Prune               bool
        MultiClusterAppName string
        **ValuesYaml**          string
    }
