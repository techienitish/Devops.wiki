**1 # kubernetes-readiness-probe-failed-error**
Error --> 'Readiness probe failed: Get http://172.17.0.6:3003/: dial tcp 172.17.0.6:3003: getsockopt: connection refused'.

Solution 1 👍 

For anyone else here, if using helm to manage your deployments, you need to set initialDelaySeconds it in the deployments.yaml template in the /templates folder under livenessProbe. The livenessProbe will force restart your pod if the probe cannot connect, as was happening with mine. It wasn't giving my application enough time to build.

readinessProbe failure - k8s will not route traffic to pod;
livenessProbe failure - k8s will restart the pod
startup prove failed 
![image](https://github.com/techienitish/Devops/assets/31744247/b395ab9a-77e4-49ab-bbbd-31ac80a97af5)
