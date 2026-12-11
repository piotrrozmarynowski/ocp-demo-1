# ocp-demo-1

Aplikacja demo do uruchomienia w openshift.

Pokazuje "Hello world" + datę i czas uruchomienia.

## Instalacja

### Wersja 1 - budowanie w klastrze
```bash
oc new-project ocp-demo  
oc new-app nodejs~https://github.com/piotrrozmarynowski/ocp-demo-1.git --name=ocp-demo-1 --strategy=source
oc expose svc/ocp-demo-1
oc get route ocp-demo-1
```


### Wersja 2 - Lokalny build obrazu

```bash
# 1. Zbuduj obraz lokalnie
docker build -t ocp-demo-1:latest .

# 2. (jednorazowo, admin klastra) wystaw wewnętrzny rejestr na zewnątrz
oc patch configs.imageregistry.operator.openshift.io/cluster \
  --type merge -p '{"spec":{"defaultRoute":true}}'

# 3. Zaloguj się do rejestru OpenShift i wypchnij obraz
REGISTRY=$(oc get route default-route -n openshift-image-registry -o jsonpath='{.spec.host}')
PROJECT=$(oc project -q)
docker login -u "$(oc whoami)" -p "$(oc whoami -t)" "$REGISTRY"
docker tag ocp-demo-1:latest "$REGISTRY/$PROJECT/ocp-demo-1:latest"
docker push "$REGISTRY/$PROJECT/ocp-demo-1:latest"

# 4. Wdróż z ImageStream (powstał przy pushu) i wystaw
oc new-app --image-stream=ocp-demo-1:latest --name=ocp-demo-1
oc expose svc/ocp-demo-1
```

