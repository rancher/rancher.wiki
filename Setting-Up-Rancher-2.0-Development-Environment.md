[Setting up for Rancher development](#setting-up-for-rancher-development)

[Set up GoLand](#set-up-goland)

[Set up VSCode](#set-up-vscode)

[Setting up and running the Tests](#setting-up-and-running-the-tests)

[Helpful Scripts](#helpful-scripts)

[Gotchas](#gotchas)

[Next Steps](#next-steps)

[Learning Resources](#learning-resources)



# Setting up for Rancher development
This page will go over setting up your environment for development work on the current version of rancher. This is primarily built on the premise of setting up in a MacOS environment, but most of it should carry over to linux as well.

## Install Dependencies
- ### Go
  Rancher is built in Go, which can be downloaded here: [https://golang.org/dl/](https://golang.org/dl/). Alternatively, on MacOS it can be installed with [homebrew](https://brew.sh/) using the following command: `brew install go`

  additionally, you should add the gopath bin directory to your path. Add the following to your .bashrc or other shell file
  ```
  export PATH=${GOPATH//://bin:}/bin:$PATH
  ```
- ### Kubernetes
  The local Rancher instance will be hosted in an installation of Kubernetes. Typically this will be done with a local cluster, but you can also launch one in the cloud and simply point your Kubeconfig there. A local cluster can be setup in a variety of ways, but typically we use:
  - [k3d](https://github.com/rancher/k3d)
    - The big advantage of k3d, besides the speed of k3s, is that you can create a multi-cluster setup locally. The downside is that you won't have the full K8's feature set, see the [k3s repo](https://github.com/rancher/k3s) for more info on that. The readme has install instructions, note that you'll have to point Rancher at the custom kube config since it lives in a non-standard location. 
  - [Rancher Desktop](https://rancherdesktop.io/)
    - To install rancher desktop, go to the [github releases for the project](https://github.com/rancher-sandbox/rancher-desktop/releases). Under "Assets", click the architecture for your target system. When installing, select "dockerd (moby)"as the container engine. You can use containerd instead, but you will need to install different/additional tools and [will face some limitations](https://github.com/containerd/nerdctl#unimplemented-docker-commands). 
    - After installing the container engine, run rancher desktop. Click the Rancher Desktop icon in the toolbar and click "Preferences". Go to "Supporting Utilities". At minimum, install docker and kim (if you chose containerd in the previous step, install nerdctl instead of docker). You can install helm/kubectl here as well, but you can also use an existing install or another method (such as homebrew) to provide these tools.
    - Due to Rancher desktop's integration with k3s/traefik, you may experience difficulty with running rancher (and other images) using port 80/443. You can get around this by using a different port on your host (for example `sudo docker run -d --restart=unless-stopped -p 80:80 -p 443:443 --privileged rancher/rancher` becomes `docker run -d --restart=unless-stopped -p 8080:80 -p 8443:443 --privileged rancher/rancher`, and will allow you to view the rancher UI at https://localhost:8443).

- ### IDE
  Most of us at Rancher use GoLand or VSCode, and the rest of this document will be written assuming you are as well, but there are several options
  - [GoLand](https://www.jetbrains.com/go/)
  - [vim + vim-go](https://github.com/fatih/vim-go)
  - [VSCode](https://github.com/microsoft/vscode)
  - [Atom + go-plus](https://atom.io/packages/go-plus)

- ### ngrok
  ngrok allows you to forward an external url to your local webservers. It is available here: https://ngrok.com. On MacOS it can be installed via homebrew with the command `brew install --cask ngrok`. ngrok removes some of the difficulty of container networking. If you do not use ngrok, you will need to ensure you set up container port forwarding in order to be able to use kubectl to manange clusters underneath rancher (like the local dev cluster). Make sure to _create an account_ in order to have the full functionality. 
The ngrok config file is stored by default at `~/.ngrok2/ngrok.yml` and can be updated with the below example config to run Rancher and the rancher-webhook at the same time. If not using a paid version of ngrok with domain reservation drop the hostname field and ngrok will randomly generate one. 

```yaml
tunnels:
    rancher:
        addr: 8080
        bind_tls: true
        proto: http
        hostname: <requires paid version>
    webhook:
        addr: https://localhost:9443
        bind_tls: true
        proto: http
        hostname: <requires paid version>
```

You can also create an alias for rapid development with ngrok and rancher defaults: `alias ngrok-rancher="ngrok http https://localhost:8443"`

- ### Helm v2 and Tiller (Rancher <=2.4)
  Consult the ["Install Rancher Helm"](https://github.com/rancher/rancher/wiki/Setting-Up-Rancher-2.0-Development-Environment#install-rancher-helm) section in order to set up ```rancher-helm``` and ```rancher-tiller```. Alternatively, you can [download the two binaries](https://github.com/rancher/helm/releases) and move them to your ```PATH``` (usually in ```/usr/local/bin```).


## Clone repo and set up project structure.
To start, you will likely only need to clone the [rancher/rancher](https://github.com/rancher/rancher) repository
You should create your own fork of rancher/rancher and then clone the repository to your local machine.
`git clone https://github.com/<my_github>/<rancher_fork_name>.git`

- ### Setting up remotes
In order to avoid accidentally creating a branch in the rancher/rancher repo please set your remote accordingly with your fork. 
```
origin    git@github.com:AwesomeContributor/rancher.git (fetch)
origin    git@github.com:AwesomeContributor/rancher.git (push)
upstream    https://github.com/rancher/rancher.git (fetch)
upstream    https://github.com/rancher/rancher.git (push)
```
HTTPS urls allow for unauthencitcated cloning and pulling. Futhermore, you have 2-factor auth set up (**right?**) and https pushing will fail. 
To get the most up-to-date version run:

 `git fetch upstream`

## Set up GoLand
If you would like to use GoLand there are a few things to do here.

### Set go mod or GOPATH
* If using a version of rancher on go mod, in `preferences -> Go -> Go Modules` select "Enable Go Modules" and also "Vendoring mode". 
* If not using go mod, the GOPATH for a given project should be one step up from the `src` folder. Set this in `preferences -> Go -> GOPATH -> Project GOPATH`. 

### Set up the build target
  Click the `Run` menu option and select `Edit Configurations`. Click the + to add a template and select `Go Build`
  - In files select the main.go file
  - add environment variable `KUBECONFIG` set to `{homedirectory}/.kube/config` (on mac `/Users/<username>/.kube/config`)
  - change go tool arguments to `-gcflags="-N -l"`
  - change program arguments to `--add-local=true`
  - add env variable `CATTLE_DEV_MODE` set to `30` (avoids losing cattle election in local dev env)
  - add env variable `CATTLE_SYSTEM_CHART_DEFAULT_BRANCH` set to the dev branch that you are using system charts from. e.g. in Rancher 2.5, it would be `dev-v2.5`, in Rancher 2.6 it would be `dev-v2.6`.
  - (optional) add env variable `CATTLE_BOOTSTRAP_PASSWORD` set to `admin` (avoids the need to go back to kubectl to get it)

### (Optional) Add k3d to the "Before launch" Section
  Click the "Before launch" dropdown and create an external tool. You can create two external tools that run the following in sequence:
  - `k3d cluster delete <dedicated-test-cluster-name>`
  - `k3d cluster create <dedicated-test-cluster-name>`
  - these external tools will execute before the rest of your build target starts


![](https://i.imgur.com/1lzSadD.png)


### Run
Start the build in GoLand. The service will be available at http://localhost:8080. Ignore the scary cert warning (or use ngrok as a way around.

## Set up VSCode 
The VSCode setup is painless to get started [download VSCode](https://code.visualstudio.com/Download) and run `code <path_to_rancher_clone>`

### Download extensions. 
To get started, you only need the [GO](https://marketplace.visualstudio.com/items?itemName=golang.go) extension, but here is a list of some other extensions you might find useful in the future.
- [Kubernetes](https://marketplace.visualstudio.com/items?itemName=ms-kubernetes-tools.vscode-kubernetes-tools)
- [TerraForm](https://marketplace.visualstudio.com/items?itemName=HashiCorp.terraform)
- [Go Template Support](https://marketplace.visualstudio.com/items?itemName=jinliming2.vscode-go-template)

### Create LaunchFile
[Create a launch.json](https://code.visualstudio.com/docs/editor/debugging#_launch-configurations) file to hold your debug configuration.
Inside your launch.json file add the following content.
``` json
{
    "name": "Run Rancher",
    "type": "go",
    "request": "launch",
    "mode": "debug",
    "program": "main.go",
    "env": {
            // Enter the path of kubeconfig of a running cluster or delete the line to use the default KUBECONFIG.
        "KUBECONFIG": "<KUBE_CONFIG_PATH>",
        "CATTLE_DEV_MODE": "30",
        "CATTLE_SYSTEM_CHART_DEFAULT_BRANCH": "release-v2.7",
        "CATTLE_BOOTSTRAP_PASSWORD": "<admin_password>",
    },
    "output": "rancher_debug",
    "args": [
        "--trace=false",
        "--add-local=true",
        "--no-cacerts"
    ]
},
```

### Run
And That's it just hit the select the debug tab and run Rancher.
Rancher will be available at https://localhost:8443. Ignore the cert warning (or use ngrok as a way around)

### (Optional) Add k3d "preLaunchTask"
We can duplicate our `launch.json` configuration and add a `preLaunchTask` to one of them, which allows us to have the option of running Rancher on a pre-existing cluster or a fresh cluster while debugging.

First, [create a new task.json](https://code.visualstudio.com/docs/editor/tasks#_custom-tasks) file if one does not already exist.
To do this we can open the quick menu with `CMD-SHFT-P || CTRL-SHFT-P` type and select `Configure Task` then select `Create tasks.json file from template entry` then select `Other`. 
Replace the example task with the following task and save the file.

``` json
{
    "label": "k3d-reset",
    "type": "shell",
    "command": "KUBECONFIG=${userHome}/vscode-kubeconfig.yaml k3d cluster delete vscode-cluster;KUBECONFIG=${userHome}/vscode-kubeconfig.yaml k3d cluster create vscode-cluster",
    "problemMatcher": [],
    "group": {
        "kind": "build",
        "isDefault": true
    }
},
```
Open your launch.json `CMD-p || CTRL-p` and type launch.json.
Update the replace the `Run Rancher` target with the following json.
This will give you two debug options `Run Rancher`, which will run Rancher on a fresh cluster. and `Only Run Rancher`, which will run Rancher but not reset your cluster.
``` json
{
    "name": "Run Rancher",
    "type": "go",
    "request": "launch",
    "mode": "debug",
    "program": "main.go",
    "env": {
        "KUBECONFIG": "${userHome}/vscode-kubeconfig.yaml",
        "CATTLE_DEV_MODE": "30",
        "CATTLE_SYSTEM_CHART_DEFAULT_BRANCH": "release-v2.7",
        "CATTLE_BOOTSTRAP_PASSWORD": "<admin_password>",
    },
    "output": "rancher_debug",
    "args": [
        "--trace=false",
        "--add-local=true",
        "--no-cacerts"
    ],
    "preLaunchTask": "k3d-reset"
},
{
    "name": "Only Run Rancher",
    "type": "go",
    "request": "launch",
    "mode": "debug",
    "program": "main.go",
    "env": {
        "KUBECONFIG": "${userHome}/vscode-kubeconfig.yaml",
        "CATTLE_DEV_MODE": "30",
        "CATTLE_SYSTEM_CHART_DEFAULT_BRANCH": "release-v2.7",
        "CATTLE_BOOTSTRAP_PASSWORD": "<admin_password>",
    },
    "output": "rancher_debug",
    "args": [
        "--trace=false",
        "--add-local=true",
        "--no-cacerts"
    ]
},
```



### Changing to rancher-machine
When you are adding a new cluster, you might not see all of the drivers (for e.g. Digital Ocean). To see all the drivers to create a cluster on different cloud providers, switch to rancher-machine by following instructions on this [page](https://github.com/rancher/rancher/wiki/Developing-Docker-Machine#running-docker-machine-on-rancher-locally). Ensure `rancher-machine --version` doesn't fail (returns something like `rancher-machine version dev, build HEAD`).

### Changing the password
You have the option here to change the password (from the default of `admin`). If you are running rancher on AWS or any other external hosting, or it in any way is available to the outside world, you _must_ change this, or you will have an _extremely_ bad and expensive time, with many large unwanted nodes and workloads spun up in short order. Note, however, that the tests expect the default username/password combo of `admin`/`admin`, and so if you are running in a way that the instance is not available to the outside world and does not have any production keys, you can simply re-enter the password as `admin`

### Preventing exposure of API Keys and other sensitive information
[git-secrets](https://github.com/awslabs/git-secrets#git-secrets) is useful for preventing accidental exposure of sensitive information when committing code. On MacOS run 
``` brew install git-secrets ```
Then add hooks to the repo
```
cd /path/to/my/repo
git secrets --install
git secrets --register-aws
```
### ngrok
If you are running through ngrok, make sure to go to the settings tab and change the `server-url` field to match your ngrok https forwarding address



# Setting up and running the Tests

## Install Dependencies
- ### Install rancher-helm
  - Clone [https://github.com/rancher/helm](https://github.com/rancher/helm) into $GOPATH/src/k8s.io. __You must be in the k8s path!__
  - Change to rancher-2.14 branch (this might change in future, check repo)
  - Run `GO111MODULE="off" make bootstrap build`
  - Rename bin/tiller & bin/helm to bin/rancher-tiller & bin/rancher-helm
  - Copy bin/rancher-tiller & bin/rancher-helm to /usr/local/bin and chmod u+x
  - Alternatively you can run `make build-cross` and use `_dist/darwin-amd64/rancher-tiller`
- ### Install rancher-machine
  - Clone https://github.com/rancher/machine into $GOPATH/src/github.com/docker
  - In cmd/rancher-machine run `go build`
  - Copy rancher-machine to /usr/local/bin
- ### Install Python 3.7
  On mac it can also be installed via homebrew. See [here](https://docs.python-guide.org/starting/install3/osx/). Just running `brew install python` should get you there.
  If pip or pip3 isn't available after installing via homebrew, try running `brew postinstall python`.

- ### Upgrade pip
  ```sh
  sudo pip3 install --upgrade pip
  ```
- ### install virtualenv

  ```sh
  sudo pip3 install virtualenv
  ```
- ### create a virualenv directory
  You can place this wherever you choose, but the rest of the docs and the scripts below will assume it is placed at `$HOME/.venv/rancher`
  ```sh
  mkdir -p ~/.venv/rancher
  virtualenv -p python3 ~/.venv/rancher
  ```
- ### Activate the virtual environment
  ```sh
  source ~/.venv/rancher/bin/activate
  ```
  To deactivate, run `deactivate`. There is a hook below in the scripts section to handle this for you automatically, assuming you followed the setup outlined in this document
- ### Install tox
  Rancher uses [tox](https://pypi.org/project/tox/) for running tests
  ```sh
  pip install tox
  ```
- ### Run the tests
  ```sh
  cd tests/integration/
  tox
  ```
**hints**: make sure the password for `admin` is also `admin`

- ### Writing tests
  You can refer this README from client-python for steps on using create/update/delete/list calls and other 
  actions on resources in tests  
  https://github.com/rancher/client-python/blob/master/README.md


# Helpful Scripts
Assuming the directory structure outlined above, these scripts help to reduce some of the tedium in keeping your environment set up locally.
They assume you have the following environment variables set
- `RANCHER_DEV_ROOT_DIR`: as describe above, the folder in which all of your other rancher projects are contained
- `RANCHER_VENV_DIR`: the directory you chose for your virtual environment, e.g. `$HOME/.venv/rancher`

### go
```sh
function cowhand_go {
  cd "$RANCHER_DEV_ROOT_DIR/$1/src/github.com/rancher/$1"
}
```
Since the directory structure is a bit terse, this is just a shortcut to a long cd path
e.g. `cowhand_go rancher` will take you to `RANCHER_DEV_ROOT_DIR/rancher/src/github.com/rancher/rancher`

### github
```sh
function cowhand_github {
  open https://github.com/rancher/$1
}
```
This only works on mac, but it will open your browser to the appropriate repo.
e.g. `cowhand_github types` will open your browser to `https://github.com/rancher/types`

### activate
```sh
function cowhand_activate {
  source $RANCHER_VENV_DIR/bin/activate
}
```
this activates your rancher virtual environment

### deactivate
```sh
function cowhand_deactivate {
  deactivate
}
```
this deactivates your rancher virtual environment

### link
```sh
function cowhand_link {
  if [ ! -d vendor ]; then
    echo Run in project root where vendor is
    return 1
  fi
  for i
  do
    if echo $i | grep /; then
        echo "names cant have / in them"
        return 1
    fi

    if [ -d vendor/github.com/rancher/$i ]; then
        rm -rf vendor/github.com/rancher/$i
    elif [ -e vendor/github.com/rancher/$i ]; then
        rm vendor/github.com/rancher/$i
    fi
    mkdir -p vendor/github.com/rancher/$i
    (
        cd vendor/github.com/rancher/$i
        ln -s ./../../../../../../../../../${i}/src/github.com/rancher/${i}/[^v]* .
    )
  done
}
```
This links rancher subprojects into the current rancher project.
e.g. if you are in your `rancher/rancher` directory, to link in local changes from your `rancher/types` directory, you would run `cowhand_link types`.

Note that this will generate a large git diff, as an entire subtree has been modified.

### unlink
```sh
function cowhand_unlink {
  if [ ! -d vendor ]; then
    echo Run in project root where vendor is
    return 1
  fi

  for i
  do
    git checkout -f "vendor/github.com/rancher/$i"
    git clean -xdff "vendor/github.com/rancher/$i"
  done
}
```
The opposite of link, to go back to a normal state. For example to unlink local changes `rancher/types` from within your `rancher/rancher` directory, run `cowhand_unlink types`.

### clone
```sh
function cowhand_clone {
  newDir=$RANCHER_DEV_ROOT_DIR/$1/src/github.com/rancher/$1
  mkdir -p $newDir
  git clone "https://github.com/rancher/$1.git" $newDir
}
```
Just a shorthand way of cloning rancher repos into the prescribed folder structure

### remote
```sh
function cowhand_remote {
  git remote add upstream https://github.com/rancher/$1.git
  git remote set-url origin git@github.com:<YOUR USERNAME>/$1.git
  git remote -vv
}
```
You need to modify this one but it will correctly set up your remotes assuming you have forked the repository.
`git pull upstream master` to refresh your local copy. 

### clean
```sh
function cowhand_clean {
  git clean -xdff
}
```
Helpful for removing state between dev builds

### Tying it all together
If you'd like to consolidate these all to one command, here is the function to do so
```sh
function cowhand {
  toExec=$1
  shift
  case "$toExec" in
    "go" | "g")
      cowhand_go $@
      ;;
    "github" | "gh")
      cowhand_github $@
      ;;
    "activate" | "a")
      cowhand_activate $@
      ;;
    "deactivate" | "d")
      cowhand_deactivate $@
      ;;
    "link" | "l")
      cowhand_link $@
      ;;
    "unlink" | "u")
      cowhand_unlink $@
      ;;
    "env" | "e")
      cowhand_env_hook $@
      ;;
    "clone" | "c")
      cowhand_clone $@
      ;;
    "clean" )
      cowhand_clean $@
      ;;
    "remote" )
      cowhand_remote $@
      ;;
    *)
      echo "You have failed to specify what to do correctly."
      ;;
  esac
}
```
e.g. to run `cowhand_link types` run `cowhand l types`.

### CD Hook

To tie into your shell, you can use this cd hook.
This looks for a .gopath file up the tree from a given directory, and if it has contents uses those as gopath, or if it is empty, just sets it's containing dir as gopath. Similarly, if it finds a .venv file, it will use the env specified within.
```

findGopath () {
  cdir=$PWD
  while [ "$cdir" != "/" ]; do
    if [ -e "$cdir/.gopath" ]; then
      if [ "$cdir" == "$HOME" ]; then
        _locality="global"
      else
        _locality="local"
      fi

      _gopath=$(cat $cdir/.gopath)
      if [ -n "$_gopath" ]; then
        _type="explicitly set"
      else
        _type="inferred"
        _gopath=$cdir
      fi

      if [ "$_locality" == "global" ] && [ "$_type" == "inferred" ]; then
        _gopath=""
      fi

      _found="1"

      break
    fi
    cdir=$(dirname "$cdir")
  done

  if [ -z "$_found" ] && [ -e "$HOME/.gopath" ]; then
    _gopath=$(cat $HOME/.gopath)
    _locality="global"
    if [ -n "$_gopath" ]; then
      _type="explicitly set"
    else
      _type="inferred"
      _gopath=$HOME
    fi

    if [ "$_locality" == "global" ] && [ "$_type" == "inferred" ]; then
        _gopath=""
      fi

      _found="1"
  fi
  if [ "$_gopath" != "$GOPATH" ]; then
    if [ -n "_gopath" ]; then
      export GOPATH=$_gopath
      echo "Found $_locality .gopath, exporting $_type $_gopath"
    else
      echo "no .gopath found, unsetting GOPATH"
      unset GOPATH
    fi
  fi
  unset cdir
  unset _found
  unset _gopath
  unset _type
  unset _locality
}

findVenv () {
  cdir=$PWD
  while [ "$cdir" != "/" ]; do
    if [ "$cdir" != "$HOME" ] && [ -e "$cdir/.venv" ]; then
      _venv=$(cat "$cdir/.venv")
      if [ -n "$_venv" ]; then
        _found="1"
        if [ -n "$VIRTUAL_ENV" ]; then
          _current=$(basename $VIRTUAL_ENV)
        fi

        if [ "$_current" != "$_venv" ]; then
          source "$HOME/.venv/$_venv/bin/activate"
          echo ".venv file found, activating environment \"$_venv\""
        fi
      fi
      break
    fi

    cdir=$(dirname "$cdir")
  done

  if [ -z "$_found" ] && [ "$(type -w deactivate)" == "deactivate: function" ]; then
    echo "no .venv found, deactivating"
    deactivate
  fi
  unset cdir
  unset _found
  unset _venv
  unset _current
}


cd () {
  builtin cd "$@"
  findGopath
  findVenv
}
```

### Other

For airgap, generating image lists, etc., check out [the specific page on the subject](https://github.com/rancher/rancher/wiki/Generating-Image-Lists-Locally-for-Airgap-and-More).

# Gotchas
`panic: creating CRD store customresourcedefinitions.apiextensions.k8s.io is forbidden: User "system:anonymous" cannot list customresourcedefinitions.apiextensions.k8s.io at the cluster scope`
Check your kubectl context

`Firefox can’t establish a connection to the server at wss://$YOUR_NAME_HERE/v3/subscribe?sockId=1`.
[Firefox has a bug with self-signed certificates on Web Sockets](https://bugzilla.mozilla.org/show_bug.cgi?id=594502) as of March 2023.

# Next Steps

## Provisioning a cluster

After you have a locally running Rancher instance, you can use it to provision a cluster in a cloud provider such as GKE or Digital Ocean. See the following documentation: https://rancher.com/docs/rancher/v2.x/en/cluster-provisioning/

### Local setup

Since you are working with a local instance, you need to setup ngrok which will allow non-local resources to access it: `ngrok http https://localhost:8443`, then view the printed link in your browser as https: `https://xyz.ngrok.io/` and make sure you can login. Finally go to `settings -> server-url` and add that url there.

### Linode

Linode follows the same track as other Rancher launched providers such as Digital Ocean, however it needs an updated driver. Click `Tools` -> `Drivers` and then `Node Drivers`. Deactivate (or delete) the existing Linode driver and click `Add Node Driver`, then input the following: 

* Download-URL: https://github.com/linode/docker-machine-driver-linode/releases/download/v0.1.8/docker-machine-driver-linode_darwin-amd64.zip
* Custom-UI-URL: https://linode.github.io/rancher-ui-driver-linode/releases/v0.2.0/component.js
* Whitelist-Domains: linode.github.io

Click Create, then go back to Global -> Clusters and hit `Add Cluster`. You should see Linode now. If you have any more problems try deactivating/activating again to get it to register. 

## Rancher Development Overview

https://github.com/rancher/rancher/wiki/Rancher-2.x-Development-Overview

# Learning Resources

The best place to learn about 

Rancher 2.x has been built using Kubernetes with heavy use of [Custom Resources](https://kubernetes.io/docs/concepts/extend-kubernetes/api-extension/custom-resources/). The following videos might be helpful to get started with CRDs.

* [Writing Kubernetes Controllers for CRDs: Challenges, Approaches and Solutions - Alena Prokharchyk](https://www.youtube.com/watch?v=7wdUa4Ulwxg)
* [Extending Kubernetes 101](https://www.youtube.com/watch?v=yn04ERW0SbI)
* [Kubernetes Feature Prototyping with External Controllers and Custom Resource Definitions](https://www.youtube.com/watch?v=fnSNPgwXcUc)
* [Extending the Kubernetes API: What the Docs Don't Tell You](https://www.youtube.com/watch?v=PYLFZVv68lM)
* [client-go: The Good, The Bad and The Ugly](https://www.youtube.com/watch?v=Q88kI8X5R48)
* [Extending Kubernetes: Our Journey & Roadmap](https://www.youtube.com/watch?v=KVEKkr7-IJI)
