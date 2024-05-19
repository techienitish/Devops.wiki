Health checks[¶](https://www.kaggle.com/code/residentmario/notes-on-kubernetes-production-best-practices#Health-checks)
Containers have readiness probes

Readiness probes are run throughout the lifecycle of the container, at set intervals and with set response timers. Failing a readiness probe will take the container out of the service routing table until such time as it passes the readiness probe again.
Kubelet by default assumes that contains that have finished startup are ready to recieve traffic, and are always healthy so long as they have not crashed. If the container isn't actually ready to recieve traffic until later on, this will result in traffic hitting the container too early.
Well-designed services enforce non-null readiness probes in all applications, even those which are indeed instantaneously available.
The actual readiness probe definition is an instruction that looks something like this:
readinessProbe:
exec:
command:
- cat
- /tmp/healthy
initialDelaySeconds: 5
periodSeconds: 5
Containers crash when there's a fatal error

An example of a bad behavior would be having only application-level restarts in the container that toggle the readiness probe, without ever actually allowing the container to crash and be kubectl-restarted.
The failure cases being overly aggressive about your restart policy can create is documented in ["Kubernetes Liveness and Readiness Probes Revisited"](https://blog.colinbreck.com/kubernetes-liveness-and-readiness-probes-revisited-how-to-avoid-shooting-yourself-in-the-other-foot/#letitcrash).
Configure a passive liveness probe

The liveness probe is designed to restart the container when the container gets fatally deadlocked. For example, if it is processing an infinitely hard request.
Every service should at a minimum have a passive liveness probe.
A particularly bad failure scenario is a container deadlocking which has a readiness probe but no liveness probe. This will cause the container to leave the service rotation, but to keep running forever, until or unless the container process itself fails. This is a waste of resources. Always configure a passive liveness probe.
Liveness probe values are not the same as readiness

If a container fails a liveness check and a readiness check simultaneously, it will detach from the service and begin shutdown simultaneously. This can cause dropped connections, as the live connections may not be rebalanced fast enough. And hence, transient service failures.
Liveness probes should run at different time offsets from readiness probes in order to avoid this problem. That way, if there is a state failure which causes both probes to fail, the detatch and restart procedures will be handled at separate times.