# Lab de práctica CKA en Cisco dCloud

Laboratorio para practicar el examen **CKA (Certified Kubernetes Administrator)** con un simulador web que se parece al examen real. Todo se usa desde el navegador: la pregunta a la izquierda y una terminal de `node-1` a la derecha. No hace falta entrar a los nodos ni a Ansible.

> **Versión de Kubernetes:** v1.37.4 (el cluster B arranca en v1.37.3 a propósito, para la pregunta de upgrade).

---

## Índice

1. [Cómo entrar](#1-cómo-entrar)
2. [Las tres páginas del portal](#2-las-tres-páginas-del-portal)
3. [Cómo hacer un simulacro](#3-cómo-hacer-un-simulacro)
4. [Qué hay en el lab](#4-qué-hay-en-el-lab)
5. [Qué NO hay en el lab](#5-qué-no-hay-en-el-lab)
6. [Topología](#6-topología)
7. [Para el administrador del lab](#7-para-el-administrador-del-lab)
8. [Problemas comunes](#8-problemas-comunes)

---

## 1. Cómo entrar

### Requisitos
- Acceso a la sesión de dCloud del lab (te la comparte el administrador).
- **Cisco Secure Client** (AnyConnect) instalado en tu computadora.
- Un navegador moderno (Chrome, Edge, Firefox o Safari).

### Pasos
1. En la sesión de dCloud, abre **Details → VPN Connection** (o el nodo *Cisco Secure Client* del diagrama) y copia el host, usuario y contraseña de la VPN de **esa sesión**.
2. Conéctate con Cisco Secure Client usando esos datos.
3. Abre en el navegador cualquiera de las dos:

   ```
   https://198.18.130.10      (recomendada, cifrada)
   http://198.18.130.10       (también funciona)
   ```

   El certificado HTTPS es **autofirmado** (la IP es interna del lab), así que la primera vez el navegador muestra una advertencia. Es esperado: elige *Avanzado → Continuar a 198.18.130.10*. El tráfico ya va cifrado además por la VPN.

4. Antes de empezar, entra a **Estado del lab** y confirma que todo salga en verde.

> Las credenciales de la VPN cambian en cada sesión de dCloud. Nunca las subas a GitHub.

### ¿Y por SSH?
No es necesario para practicar: la pestaña **Terminal** del simulador ya es una consola de `node-1`. Si el administrador te dio acceso, también puedes entrar con `ssh <usuario>@198.18.130.10` mientras estás en la VPN.

---

## 2. Las tres páginas del portal

| Página | URL | Para qué sirve |
|---|---|---|
| **Simulador** | `https://198.18.130.10/` | La pregunta a la izquierda y, a la derecha, las pestañas **Terminal**, **Docs**, **Solución** y **Notas**. Arriba: tiempo restante (2 h, se puede pausar), **Flag** y navegación entre preguntas. |
| **Hoja de respuestas** | `https://198.18.130.10/hoja.html` | Un círculo por pregunta con el avance (tareas completas / totales). **Verificar todas** revisa en el lab lo que ya resolviste. |
| **Estado del lab** | `https://198.18.130.10/estado.html` | Comprueba que las 11 VMs respondan y que cada entorno esté como al inicio del examen. |

Detalles del simulador:
- **Terminal:** shell en `node-1` con `kubectl`, autocompletado y el alias `k`. Desde ahí haces `ssh <nodo>` cuando la pregunta lo pide, igual que en el examen.
- **Docs:** documentación oficial de Kubernetes. Si tu navegador no la deja mostrar dentro de la página, ábrela en otra pestaña.
- **Solución:** está oculta; se muestra solo si das clic en *Mostrar solución*.
- **Notas:** se guardan en tu navegador, por pregunta.
- **Flag:** marca preguntas para regresar después.

---

## 3. Cómo hacer un simulacro

1. Revisa **Estado del lab**: todo en verde.
2. Abre el **Simulador**. El reloj arranca en 2:00:00.
3. En cada pregunta, **cambia primero al contexto** que indica el recuadro azul:
   ```bash
   kubectl config use-context k8s
   ```
4. Resuelve en la terminal. Cuando termines una, usa **Verificar esta pregunta** o la **Hoja de respuestas**.
5. Al final, **Verificar todas** te da el resultado general.

> Algunas preguntas (Q20, Q23 y Q65) rompen algo del cluster B **en el momento en que las abres**, porque si la falla estuviera puesta desde el inicio afectaría a las demás preguntas. El simulador te avisa cuando la prepara.

---

## 4. Qué hay en el lab

### Contextos de kubeconfig (en `node-1`)

| Contexto | Cluster |
|---|---|
| `k8s`, `ek8s`, `hk8s`, `ok8s` | Cluster A |
| `wk8s`, `mk8s`, `bk8s` | Cluster B |

### Entornos

| Entorno | VMs | Para qué preguntas | Cómo arranca |
|---|---|---|---|
| **A** – cluster principal | `k8s-master-0`, `k8s-node-0`, `k8s-node-1` | La mayoría (unas 71) | Funcionando, con complementos y los objetos de cada pregunta |
| **B** – administración | `wk8s-master-0`, `wk8s-node-0`, `wk8s-node-1` | etcd backup/restore, upgrade, nodos NotReady, PV de mariadb | Funcionando en v1.37.3 |
| **C** – sin cluster | `ik8s-master-0`, `ik8s-node-0` | `kubeadm init/join`, cri-dockerd | Sin cluster; con kubeadm, Docker y `/etc/kubeadm.conf` |
| **D** – migración | `mig8s-master-0` (alias `cka000059`) | Q81 | El apiserver apunta a un etcd externo que no existe |
| **E** – sin CNI | `cni8s-master-0` (alias `cka000054`) | Q74 | Cluster de un nodo `NotReady` por falta de CNI |

### Complementos del cluster A
- **Calico** como CNI (soporta NetworkPolicy).
- **metrics-server** (`kubectl top` funciona).
- **ingress-nginx** escuchando en los puertos 80/443 de los workers (clase por defecto).
- **cert-manager**.
- **CSI hostpath** con la StorageClass `csi-hostpath-sc` (permite expandir volúmenes).
- **local-path-provisioner** instalado **sin** StorageClass (la pregunta pide crearla).
- **CRDs de Argo CD** y **Helm** en `node-1`.
- El worker `k8s-node-0` tiene el label `disk=ssd`.

### Archivos y objetos sembrados
- Directorios `/opt/KU*` en `node-1` para guardar las respuestas que lo piden.
- `~/netpol/` con varias NetworkPolicies de ejemplo (solo una es la correcta).
- `~/mariadb-deployment.yaml` en el cluster B.
- Certificados de etcd en `/opt/KUCM00302/` y `/opt/KUIN00601/`, y un snapshot previo en `/var/lib/backup/` (CP del cluster B).
- El `.deb` de cri-dockerd en el home de `ik8s-master-0`.
- Namespaces, pods, deployments, PVs y PriorityClasses que mencionan las preguntas.

### Nombres y alias
Todas las VMs se resuelven por nombre desde `node-1` (`ssh k8s-node-1`, `ssh wk8s-master-0`…), y también por los alias que usan los enunciados (`cka000059`, `cka000054`, `ek8s-node-1`, `mk8s-master-0`, `bk8s-node-0`, `base`…). `example.org` y `web.k8s.local` apuntan al ingress del cluster A.

---

## 5. Qué NO hay en el lab

- **No hay respuestas aplicadas.** Todo arranca como al inicio del examen; si algo "ya está resuelto", es un error del lab: repórtalo.
- **No es el examen oficial** ni usa preguntas oficiales de la Linux Foundation. Es material de práctica.
- **No hay acceso a internet sin restricciones dentro del simulador:** la pestaña Docs solo muestra la documentación de Kubernetes.
- **No hay alta disponibilidad**: cada cluster tiene un solo control plane.
- **No hay LoadBalancer real**: los Services `LoadBalancer` se quedan en `<pending>`; usa NodePort o el ingress.
- **No se guarda el avance entre sesiones de dCloud** salvo que el administrador guarde la sesión.
- **La verificación automática es una ayuda**, no una calificación oficial: comprueba lo esencial de cada tarea. Las preguntas sin verificación aparecen como *Manual*.
- **No es multiusuario**: todos los que entren comparten los mismos clusters. Una persona por sesión.

---

## 6. Topología

Red `198.18.128.0/18` · gateway y DNS `198.18.128.1`.

| VM | IP | vCPU / RAM | Papel |
|---|---|---|---|
| `node-1` | 198.18.130.10 | 4 / 8 GB | Control: portal web, terminal, kubectl, Ansible |
| `k8s-master-0` | 198.18.130.11 | 2 / 4 GB | A – control plane |
| `k8s-node-0` | 198.18.130.12 | 2 / 4 GB | A – worker (`disk=ssd`) |
| `k8s-node-1` | 198.18.130.13 | 2 / 4 GB | A – worker |
| `wk8s-master-0` | 198.18.130.21 | 2 / 4 GB | B – control plane |
| `wk8s-node-0` | 198.18.130.22 | 2 / 2 GB | B – worker |
| `wk8s-node-1` | 198.18.130.23 | 2 / 2 GB | B – worker |
| `ik8s-master-0` | 198.18.130.31 | 2 / 3 GB | C – sin cluster |
| `ik8s-node-0` | 198.18.130.32 | 2 / 3 GB | C – sin cluster |
| `mig8s-master-0` | 198.18.130.41 | 2 / 4 GB | D – Q81 |
| `cni8s-master-0` | 198.18.130.51 | 2 / 4 GB | E – Q74 |

```
                 Internet
                    │
                 vPodGW (198.18.128.1)
                    │
  ┌──────────── Default Network 198.18.128.0/18 ────────────┐
  │                                                         │
  node-1 (.10)  ── portal https://198.18.130.10             │
  │                                                         │
  A: k8s-master-0 (.11)  k8s-node-0 (.12)  k8s-node-1 (.13) │
  B: wk8s-master-0 (.21) wk8s-node-0 (.22) wk8s-node-1 (.23)│
  C: ik8s-master-0 (.31) ik8s-node-0 (.32)                  │
  D: mig8s-master-0 (.41)    E: cni8s-master-0 (.51)        │
  └─────────────────────────────────────────────────────────┘
```

---

## 7. Para el administrador del lab

Todo se construye con Ansible desde `node-1` (`~/cka-lab/ansible`).

| Comando | Qué hace |
|---|---|
| `ansible-playbook site.yml` | Base de las VMs, containerd, Kubernetes y los clusters |
| `ansible-playbook playbooks/addons-a.yml` | Complementos del cluster A |
| `ansible-playbook playbooks/seed.yml` | Siembra el estado inicial de las preguntas |
| `ansible-playbook playbooks/portal.yml` | Portal web, terminal y nginx |
| `ansible-playbook reset.yml --limit cluster_a,control` | Reinstala un entorno (`cluster_a`, `cluster_b`, `env_c`, `env_d`, `env_e`) |
| `ansible-playbook playbooks/breaks.yml --tags q20` | Activa a mano la falla de una pregunta |

Recomendaciones:
- Con todo instalado y **sin resolver nada**, guarda la sesión de dCloud (*Save*) para tener una versión limpia.
- La plantilla de Ubuntu de dCloud trae la **misma MAC en todas las VMs**; cada VM tiene una MAC única configurada en netplan (`/etc/netplan/60-lab.yaml`). No borres ese archivo.
- La terminal web da un shell con `sudo` en `node-1`: comparte el lab solo con gente de confianza.
- No subas a GitHub contraseñas, la VPN de la sesión ni llaves SSH.

---

## 8. Problemas comunes

| Síntoma | Qué hacer |
|---|---|
| No abre `https://198.18.130.10` | Revisa que la VPN esté conectada y que la sesión de dCloud esté activa. |
| El navegador dice "La conexión no es privada" | Es el certificado autofirmado del lab: *Avanzado → Continuar*. |
| La terminal sale en negro | Recarga la página; si sigue, avisa al administrador (servicio `ttyd`). |
| **Estado del lab** marca algo en rojo antes de empezar | Avisa al administrador antes de practicar. |
| Una pregunta de "estado inicial" sale en rojo después de resolverla | Es normal: esa falla ya la arreglaste. |
| `kubectl` responde con otro cluster | Cambia al contexto que pide la pregunta (`kubectl config use-context …`). |
| Quieres repetir una pregunta | Pide al administrador un `reset.yml` del entorno. |
