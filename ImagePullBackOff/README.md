# ImagePullBackOff

When a kubelet starts creating containers for a Pod using a container runtime, it might be possible the container is in Waiting state because of ImagePullBackOff.

The status ImagePullBackOff means that a container could not start because Kubernetes could not pull a container image for reasons such as

- Invalid image name
- not - existent
- Pulling from a private registry without imagePullSecret.

The BackOff part indicates that Kubernetes will keep trying to pull the image, with an increasing back-off delay.

- First k8s will through ErrImagePull
- Kubelet will wait for some time and try again to pull image

Kubernetes raises the delay between each attempt until it reaches a compiled-in limit, which is ** 300 seconds (5 minutes) **.

## How you will find the error

kubectl describe pod <pod-name>


<img width="656" height="144" alt="Screenshot 2026-02-19 at 3 47 19 PM" src="https://github.com/user-attachments/assets/e7e70b84-8e83-4e65-bf30-214f478cc5ae" />
