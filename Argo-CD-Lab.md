First off, you will need to fork this repository: 

https://github.com/devopsjourney1/argo-examples


Then run these commands here in a terminal (ensure that you have Docker and k8s up and running): 

```bash
kubectl create namespace argocd

kubectl apply -n argocd -f https://raw.githubusercontent.com/argoproj/argo-cd/stable/manifests/install.yaml

kubectl create namespace dev
```

To access ArgoCD, we have to do a port forwarding to the GUI…and to access the GUI, we will connect to service/argocd-server

```
kubectl port-forward service/argocd-server -n argocd 8080:443
```

Go to localhost:8080

Bypass the certificate error in your browser


Log in to Argo CD tool - default user name is admin 

But you will have a different password, to get that you will have to pull the secret like so, it will decode it with base64 as well.

Then run:

```
kubectl -n argocd get secret argocd-initial-admin-secret -o jsonpath="{.data.password}" | base64 -d
```

Ignore the % sign at the end if you see on in the pwd.  Also, try Firefox if Chrome is complaining too much!

Now let’s deploy our first app here to understand Argo CD better!


we have 2 apps - one deployed using helm and another using kustomize

Then do new App-> for name call it helm-webapp-dev

helm-webapp-dev

Project name - just select default

Then for Sync Policy either manual or automatic

If you select manual argo cd will detect the changes in your github repository, but will not apply them to your k8s cluster.  So you would need to go into argo cd and hit the sync button before your changes come into effect

Automatic - you do NOT need to sync manually, Argo will pull and apply your changes from git to the k8s. cluster

Most companies starting with Argo go with automatic for their dev environments and manual for their production env (to minimize risk initially until they’re comfortable with Argo CD)


We will start with Manual

Sync Options, just select Auto-create namespace which will create a namespace if it doesnt already exist in your cluster…

For source->repository URL,  put in your fork of the repository

Then for path select helm-webapp (that is in the repo)

Then for destination, put in the auto-suggestion:

<img width="649" alt="Screenshot 2023-12-08 at 7 09 38 AM" src="https://github.com/varoonsahgal/argo-examples/assets/25653204/eb45303f-fe4d-4135-b041-004df3876853">

￼

It’s Pretty common for a single installation of ArgoCD to control deployment to multiple k8s clusters…

then select dev for namespace


Underneath you will see it’s detected this as a helm deployment

For values file, put in values-dev.yaml - this just takes out a custom header and outputs to the user…

Then, go ahead and hit create up top.



Now, it will say OUt of Sync, because even though Argo CD can see our application files in github, it does not see this application in the K8s cluster itself.

This is b/c we set it to manual syncing.  So, you just need to hit the Sync button and then hit Synchronize


You can then see a grahpical representation of the application - you can see the service, replicaseet, deployement and pods…


Then if you do a kubectl get all -n dev in your terminal you can see everything we just created from ArgoCD and Helm

to access the app you can do the same port forwarding command:



```
kubectl port-forward service/myhelmapp 8888:80 -n dev
```

Then, go to localhost:8888 to see the application running


Let’s turn on auto-sync now in Argo and make a change to our app and then see how Argo automatically picks up the change…


Go to your Argo app -> Details -> enable Auto-sync:


￼
<img width="585" alt="Screenshot 2023-12-08 at 7 09 13 AM" src="https://github.com/varoonsahgal/argo-examples/assets/25653204/6c320047-8752-457e-9758-eb67a6aee3f5">



Then, in values-dev.yaml in the github app, change the replicas from 5 to 2…commit to github

Go back to Argo CD webpage, hit refresh in the app and then you should see that Argo CD will ensure that you only have 2 pods now!


What if we want to rollback to our old config where we had 5 pods?

we have 2 options: 

1. Do it in Github

Let’s use the 2nd option in the Argo UI:

2. Click on History, find the last Revision -> 3 dots on the right -> Rollback.  Hit OK to the message…


Go ahead and turn auto-sync back on and you will see it then goes back to 2 pods since that is what you have defined in github.
****
# Adding Kustomize

Let’s create a new application using Kustomize now.

Go to the new app option and then call it kustom-app-dev

Then, go with project name of default, sync policy of automatic and then for source, for the repository name use the same repository - argo-examples, then for path choose overlays:


<img width="997" alt="Screenshot 2023-12-08 at 8 09 56 AM" src="https://github.com/varoonsahgal/argo-examples/assets/25653204/15066eb2-1983-42d8-9ef5-cb04b2ffb335">

Then, put in namespace of dev and have it auto-sync the namespace as well.  You can leave the Kustomize options alone.

