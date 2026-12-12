# ocp-demo-1

Aplikacja demo do uruchomienia w openshift.

Pokazuje "Hello world" + datę i czas uruchomienia.

## Instalacja
```bash
oc new-project ocp-demo  
oc new-app nodejs~https://github.com/piotrrozmarynowski/ocp-demo-1.git --name=ocp-demo-1 --strategy=source
oc expose svc/ocp-demo-1
oc get route ocp-demo-1
```

