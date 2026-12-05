# Relatório de respostas do Laboratório Final - Treinamento 200 DEV


# 3. Bloco 1 — Acesso, CLI e console (08:30–09:15)

### Tarefa 1.1 — Projeto ativo

Foi utilizado o projeto `lucas-dev-lab-final`, com o nome de exibição `Agenda lucas dev`, como projeto ativo no ambiente de laboratório.

### Tarefa 1.2 — Descobrir a API

**1. Grupo de API do recurso Route:**

O grupo de API é `route.openshift.io`, com versão `route.openshift.io/v1`.

**2. Valores aceitos para a terminação TLS:**

- **edge:** o roteador realiza a terminação TLS e utiliza HTTP na comunicação com o backend.
- **passthrough:** o tráfego é encaminhado diretamente ao destino, sem terminação TLS no roteador.
- **reencrypt:** o roteador realiza a terminação TLS e utiliza HTTPS na comunicação com o backend.

**3. Significado do campo type de um Service:**

O campo `type` determina como o Service será exposto na rede. Seu valor padrão é `ClusterIP`, que disponibiliza o serviço internamente no cluster.



### Tarefa 1.3 — Console

**1. Visualização Topology:**

Acessei a perspectiva Developer, no menu lateral fui em Workloads, acessei Topology e selecionei o projeto `lucas-dev-lab-final`, onde é possível visualizar os recursos e as aplicações do projeto.

**2. Download da CLI oc:**

Na parte superior há um ícone com um ponto de interrogação. Acessei a opção Command Line Tools pelo console do OpenShift. Na página, estão disponíveis os links para download da CLI oc, separados por sistema operacional e arquitetura. Também é possível copiar o comando de login do usuário autenticado.

**3. Definição do Deployment no API Explorer:**

Acessei o menu Administrator, entrei em API Explorer. Pesquisei pelo recurso Deployment e consultei sua definição.

- Recurso: Deployment
- API Group: apps
- API Version: v1
- Versão completa: apps/v1

## 4. Bloco 2 — Arquitetura do cluster e Operators (09:30–10:10)

### Tarefa 2.1 — Nós

O cluster possui 1 nó com papel control plane e 1 nó com papel worker. Ambos os papéis estão concentrados no mesmo nó, chamado `cluster-riopomba`, que apresenta status Ready.

O nó utiliza Kubernetes v1.35.9 e possui o sistema operacional Red Hat Enterprise Linux CoreOS 9.8.

### Tarefa 2.2 — Saúde dos Cluster Operators

Após executar `oc get clusteroperators`.

Todos os clusters apresentaram `AVAILABLE=True`, `PROGRESSING=False` e `DEGRADED=False`.

Portanto, nenhum Cluster Operator estava degradado no momento da verificação.

### Tarefa 2.3 — Pools de máquinas e Operators instalados

**MachineConfigPool master:**
- UPDATED: True
- MACHINECOUNT: 1
- READYMACHINECOUNT: 1

**MachineConfigPool worker:**
- UPDATED: True
- MACHINECOUNT: 0
- READYMACHINECOUNT: 0

**OpenShift Pipelines:**
- PHASE: Succeeded
- Versão: 1.24.3

**OpenShift GitOps:**
- PHASE: Succeeded
- Versão: 1.22.4


### Questão 2.4 — Diferença entre Node e Machine

Node é um objeto do Kubernetes que representa um nó registrado no cluster, onde os Pods são executados. Machine é um recurso do OpenShift que representa a infraestrutura computacional utilizada para provisionar uma máquina que pode compor o cluster. Portanto, Node representa o nó na camada Kubernetes, enquanto Machine representa a infraestrutura na camada de gerenciamento do OpenShift.

# Bloco 3 — Cargas de trabalho e diagnóstico

## Tarefa 3.1 — Criação e inspeção de Pod avulso

Foi criado o Pod `relogio-agenda`, utilizando a imagem `registry.access.redhat.com/ubi9/ubi-minimal`, com a política de reinicialização `restartPolicy: Never`.

O contêiner executou a mensagem inicial `agenda pronta` e permaneceu ativo por 600 segundos, utilizando o comando `sleep`.

**Validações realizadas:**

- Pod criado com status `Running` e condição `Ready`.
- Logs confirmaram a mensagem `agenda pronta`.
- A variável de ambiente `HOSTNAME` retornou `relogio-agenda`.
- O Pod apresentou zero reinicializações durante a inspeção.
- Endereço IP atribuído: `10.128.0.125`.
- Nó responsável pela execução: `cluster-riopomba`.

A inspeção com `oc describe pod` também identificou a classe de qualidade de serviço `BestEffort` e a aplicação da política de segurança `restricted-v2`. Os eventos confirmaram o agendamento, o download da imagem, a criação e a inicialização do contêiner.

## Tarefa 3.2 — Criação e escalabilidade de Deployment

Foi criado o Deployment `vitrine`, utilizando a imagem `registry.access.redhat.com/ubi9/nginx-126:latest`, com três réplicas.

Durante a execução, foi necessário configurar o comando de inicialização `/usr/libexec/s2i/run`, pois a imagem, em sua configuração padrão, apenas apresenta instruções de utilização e encerra o processo.

Após o ajuste, o Deployment alcançou três réplicas disponíveis (3/3). Em seguida, foram excluídos dois Pods individualmente para testar o mecanismo de autorrecuperação.

Em ambos os casos, o OpenShift criou automaticamente novos Pods por meio do ReplicaSet, mantendo a quantidade desejada de três réplicas.

**Resultado:** mecanismo de autorrecuperação comprovado, com três Pods em execução.

## Tarefa 3.3 — Diagnóstico de falha no download de imagem

Foi criado o Deployment `vitrine-antiga`, utilizando uma referência de imagem com a tag inexistente `versao-antiga`.

O Pod permaneceu no estado `ImagePullBackOff`, apresentando o erro `ErrImagePull`.

A análise dos eventos identificou a mensagem `manifest unknown`, indicando que a versão especificada não foi encontrada no registro de imagens. Portanto, a falha ocorreu durante o download da imagem, antes da inicialização do contêiner.

Após o diagnóstico, o Deployment `vitrine-antiga` foi removido.

## Tarefa 3.4 — Simulação de falha e CrashLoopBackOff

Foi criado o Pod `instavel`, utilizando a imagem `registry.access.redhat.com/ubi9/ubi-minimal` e a política de reinicialização `Always`.

O comando executado imprime a mensagem `iniciando` e encerra o processo com código de saída `4`.

O Pod apresentou o estado `CrashLoopBackOff`, demonstrando que o Kubernetes tentou reiniciar automaticamente o contêiner após sua falha.

**Resultados identificados:**

- Estado: `CrashLoopBackOff`.
- Código de saída: `4`.
- Quantidade de reinicializações: 3, durante a verificação.

## Tarefa 3.5 — Acesso à aplicação utilizando Port Forward

Foi realizado o encaminhamento da porta local `9100` para a porta `8080` do Deployment `vitrine`, utilizando o comando `oc port-forward`.

Inicialmente, o servidor Nginx retornou o erro HTTP `403 Forbidden`, devido à ausência de conteúdo no diretório padrão de publicação.

Após o ajuste do comando de inicialização do servidor, foi configurada uma página HTML em um diretório temporário (`/tmp/www`), permitindo que o Nginx disponibilizasse o conteúdo corretamente.

O teste realizado com `curl` retornou **HTTP 200 OK**, confirmando o acesso à aplicação por meio do encaminhamento de portas.

## Questões conceituais

### 1. Por que um Pod criado isoladamente não se recupera sozinho, enquanto um Pod gerenciado por Deployment se recupera?

Um Pod isolado não possui um controlador responsável por recriá-lo caso seja removido ou apresente falhas que provoquem seu encerramento definitivo.

Já um Deployment gerencia um ReplicaSet, que monitora continuamente a quantidade desejada de réplicas e cria novos Pods quando necessário, mantendo o estado declarado da aplicação.

### 2. Qual a diferença entre ImagePullBackOff e CrashLoopBackOff?

- **ImagePullBackOff:** ocorre quando o Kubernetes não consegue baixar a imagem do contêiner. As primeiras informações a verificar são o nome da imagem, a tag, as permissões de acesso ao registro e os eventos do Pod.

- **CrashLoopBackOff:** ocorre quando o contêiner inicia, encerra com falha e entra em um ciclo de reinicializações. As primeiras informações a verificar são o código de saída, o estado anterior do contêiner e os logs da execução anterior.


# 4 — Segurança e isolamento (10:50–11:30)

### Tarefa 4.1 — Permissões

O usuário possui permissão para criar Deployments no projeto lucas-dev-lab-final, mas não pode criar Namespaces no cluster. Também não possui permissão para ler Secrets no namespace openshift-gitops. Foram identificados seis RoleBindings no projeto: admin, openshift-pipelines-edit, pipelines-scc-rolebinding, system:deployers, system:image-builders e system:image-pullers.

### Tarefa 4.2 — Identidade da aplicação

Foi criada e mantida a ServiceAccount `agenda-sa` no projeto `lucas-dev-lab-final`. O Deployment `vitrine` utiliza `serviceAccountName: agenda-sa`; os Pods recriados desse Deployment executam com essa identidade.

### Tarefa 4.3 — UID e SCC
O projeto possui a faixa de UIDs 1001270000/10000, correspondente aos valores de 1001270000 a 1001279999. O Pod utiliza a SCC restricted-v2 e o processo principal executa com UID 1001270000. O UID não é zero porque o OpenShift aplica políticas de segurança que impedem a execução como root por padrão, atribuindo ao contêiner um UID não privilegiado dentro da faixa reservada ao projeto.

### Tarefa 4.4 — Segredo

Foi criado o Secret `conexao-agenda`, do tipo `Opaque`, com os valores de teste nas chaves `usuario` e `senha`. A senha foi decodificada a partir de Base64 e confirmou o valor `Senha123`. Ao final do bloco, o Secret foi removido e deixou de existir no projeto.

1. Qual é a diferença entre um usuário e uma ServiceAccount?

Um usuário representa uma pessoa ou identidade humana que acessa o cluster para realizar operações administrativas ou de desenvolvimento. Já uma ServiceAccount é uma identidade utilizada por aplicações e processos automatizados para acessar recursos do Kubernetes e do OpenShift, conforme as permissões concedidas.

2. O que o papel view permite? O que o papel edit acrescenta?

O papel view permite visualizar recursos do projeto, como Pods, Deployments e Services, sem modificá-los. O papel edit acrescenta permissões para criar, alterar e excluir a maioria dos recursos do projeto, permitindo administrar aplicações, mas sem conceder controle administrativo completo sobre o projeto ou o acesso a Secrets de outros projetos.

3. Em que situação o uso de anyuid pode ser justificado, e como você limitaria o impacto?

O uso de anyuid pode ser justificado quando uma aplicação legada ou específica exige executar com um UID determinado, como o UID zero (root), e não pode ser adaptada para funcionar com um UID não privilegiado. Para limitar o impacto, concederia essa SCC somente à ServiceAccount necessária, apenas no projeto correspondente, evitando sua aplicação a todos os usuários e aplicações do cluster.


# Bloco 5 — Imagens e builds (12:30–13:10)  

A estratégia S2I (Source-to-Image) é indicada quando se deseja gerar uma imagem de aplicação diretamente a partir do código-fonte, utilizando imagens construtoras prontas, sem precisar manter um Dockerfile. Ela simplifica o processo de build e padroniza a criação de imagens, sendo adequada para aplicações que seguem estruturas suportadas pelas imagens construtoras. Já a estratégia Docker é mais indicada quando há necessidade de personalizar as etapas de construção, como ocorreu no laboratório com o uso de um Dockerfile.

### Tarefa 5.1 — BuildConfig com estratégia Docker

Foi criado o BuildConfig `agenda` no projeto `lucas-dev-lab-final`, usando o repositório `https://github.com/lucasmartinssw/lab3-openshift-app` como fonte Git e a estratégia Docker. O build publicou na ImageStream `agenda`, na tag `v1`.

O build `agenda-1` terminou com status `Complete`. Também foram registrados os builds `agenda-2` e `agenda-3`, ambos com status `Complete`.

### Tarefa 5.2 — Gatilhos

O BuildConfig `agenda` possui os gatilhos reais: `GitHub`, `Generic`, `ConfigChange` e `ImageChange`. Um novo build pode ser disparado manualmente por `oc start-build agenda` e também por alterações compatíveis com os gatilhos configurados.

### Tarefa 5.3 — Tag e digest

Na ImageStream `agenda`, a tag `v1` apontava para o digest:

`sha256:d22266feb7f71d1b30fcd9d58cae226929fef6c08def42f52784f4966ab6accc`

Um digest é mais reprodutível que uma tag porque identifica exatamente o conteúdo da imagem, enquanto uma tag pode ser movida para uma versão posterior.

### Questão 5.4 — S2I versus Docker

Escolheria S2I quando o código usa uma stack suportada por uma imagem construtora e não exige etapas personalizadas. Escolheria Docker, como neste laboratório, quando o projeto precisa controlar a construção por meio de um Dockerfile e suas instruções específicas.

# Bloco 6 — Services, Routes, armazenamento e templates (13:25–13:50)

### Tarefa 6.1 — Route HTTP

- Service: `vitrine`
- Tipo: `ClusterIP`
- Porta: `8080`
- Seletor: `app=vitrine`
- Route: `vitrine`
- Hostname: `vitrine-lucas-dev-lab-final.apps.riopomba.aopatricio.com`
- Código HTTP: `200 OK`

### Tarefa 6.2 — Route com TLS

| Configuração | Valor |
|---|---|
| Route | `vitrine-tls` |
| Service | `vitrine` |
| Terminação TLS | `edge` |
| Política HTTP | `Redirect` |

### Tarefa 6.3 — Armazenamento persistente

| Propriedade | Resultado |
|---|---|
| PVC | `arquivos-agenda-pvc` |
| Status | `Bound` |
| Capacidade | `2Gi` |
| Modo de acesso | `ReadWriteOnce` |
| StorageClass | `local-path` |
| Caminho de montagem | `/opt/app-root/src/arquivos` |
| Réplicas finais | `3/3` |

**Ajustes necessários:** o PVC inicialmente permaneceu `Pending` devido ao modo `WaitForFirstConsumer` da StorageClass. Após anexar o volume ao Deployment, passou para `Bound`. Também foi necessário corrigir a conversão automática de caminhos do Git Bash, utilizando `MSYS_NO_PATHCONV=1` para garantir o caminho Linux correto. Ao final, as três réplicas foram restauradas.

### Tarefa 6.4 — Template

- Template consultado: `postgresql-persistent`
- Parâmetro de capacidade do volume: `VOLUME_CAPACITY`
- Valor padrão: `1Gi`
- Template apenas consultado, sem aplicação.

### Questões do Bloco 6

**1. Qual é a diferença entre um Service e uma Route?**

O Service permite a comunicação interna e estável com os Pods, enquanto a Route expõe o Service externamente por meio de um hostname, utilizando HTTP ou HTTPS.

**2. Qual é a relação entre PV, PVC e StorageClass?**

O PV representa o armazenamento persistente, o PVC solicita esse armazenamento e a StorageClass define como ele será provisionado.

**3. O que é um template, e quando ele é útil?**

É um modelo de configuração utilizado para criar recursos de forma padronizada e reutilizável, permitindo personalizar parâmetros sem configurar cada recurso manualmente.

# Bloco 7 — Observabilidade e diagnóstico

### Tarefa 7.1 — Consumo de recursos

Pod com maior consumo de memória: empate entre os três Pods:
Pod	Memória
vitrine-54d6dfcf6c-7t6rf	2Mi
vitrine-54d6dfcf6c-8xqwl	2Mi
vitrine-54d6dfcf6c-w24wj	2Mi

Nó com maior consumo de CPU:
Nó	CPU	CPU (%)
cluster-riopomba	2761m	36%

### Tarefa 7.2 — Eventos de aviso (Warning)

Como não havia eventos do tipo `Warning` no projeto, foi necessário gerar um erro propositalmente, criando um Pod de teste com uma imagem inexistente (`imagem-inexistente:999`).

A tentativa de baixar a imagem gerou **3 eventos Warning**, relacionados aos motivos `Failed`, `ErrImagePull` e `ImagePullBackOff`.

**Mensagem registrada:** `Failed to pull image "imagem-inexistente:999"` — a imagem não pôde ser baixada porque não foi encontrada ou o acesso foi negado.

Após a verificação dos eventos, o Pod de teste foi removido.

### Tarefa 7.3 — Métrica no console

Na perspectiva Administrator, em Observe → Metrics, foi consultada a métrica `kube_deployment_status_replicas_available` para o Deployment `vitrine`, no projeto `lucas-dev-lab-final`.

O resultado apresentado foi **3 réplicas disponíveis**, confirmando o valor esperado na Tarefa 3.2.

### Tarefa 7.4 — Logs do nó e inspeção

A coleta dos logs do serviço `kubelet` não pôde ser realizada devido à falta de permissão para acessar `nodes/proxy`. Foi necessário solicitar o acompanhamento do instrutor para essa etapa.

A inspeção do projeto foi realizada com `oc adm inspect namespace/lucas-dev-lab-final`, gerando a pasta local `inspect.local.2881011812784994196`.

A coleta foi parcialmente concluída, com restrições de acesso aos recursos `egressfirewalls`, `egressqoses` e `servicemonitors`.

1. Quando você usaria oc adm top e quando usaria o console de métricas?

O comando oc adm top é utilizado para consultar rapidamente o consumo atual de CPU e memória dos Pods e nós. Já o console de métricas permite realizar consultas mais detalhadas e acompanhar métricas específicas do cluster e das aplicações, utilizando PromQL.

2. Para que serve o must-gather, e quem costuma receber o resultado?

O must-gather serve para coletar informações de diagnóstico do cluster OpenShift, como configurações, estados dos recursos, eventos e logs. O resultado costuma ser enviado à equipe de suporte da Red Hat para análise e identificação de problemas.

3. Qual é a diferença entre um evento Normal e um evento Warning?

Um evento Normal registra acontecimentos esperados durante o funcionamento do cluster, como a criação ou inicialização de um Pod. Um evento Warning indica uma situação anormal ou problema que exige atenção, como falhas ao baixar imagens ou iniciar contêineres.

# Bloco 8 — CI com OpenShift Pipelines

### Tarefa 8.1 — Verificação do ambiente

Foi confirmado que o OpenShift Pipelines Operator estava instalado e com status `Succeeded`, na versão 1.24.3. A ServiceAccount `pipeline` já existia no projeto `lucas-dev-lab-final`. Não foi possível consultar os Pods do namespace `openshift-pipelines` devido a restrições de permissão (RBAC).

### Tarefa 8.2 — Preparação do ambiente

Foi criado o projeto de produção `lucas-prod`, com nome de exibição `Agenda lucas prod`. No projeto `lucas-dev-lab-final`, foi criado o Secret `registry-agenda`, do tipo `kubernetes.io/dockerconfigjson`, utilizando as credenciais do registry interno. O Secret foi vinculado à ServiceAccount `pipeline` para uso em operações de pull e montagem de credenciais, conforme confirmado no YAML da ServiceAccount.

### Tarefa 8.3 — Criação da Pipeline

Foi criado o PVC `fonte-agenda-pvc`, com capacidade de 1 GiB e modo de acesso `ReadWriteOnce`, além da Pipeline `agenda-pipeline`. A Pipeline foi configurada com os parâmetros `git-url` e `image`, workspace `source` e duas tarefas: `clone`, utilizando o resolver de cluster para buscar a Task `git-clone`, e `buildah`, responsável pela construção e publicação da imagem. Também foi configurado o resultado `image-digest`, vinculado ao resultado `IMAGE_DIGEST` da tarefa Buildah. O PVC permaneceu inicialmente em `Pending` devido ao comportamento `WaitForFirstConsumer` da StorageClass `local-path`.

### Tarefa 8.4 — Execução da Pipeline

Foi criado o PipelineRun `agenda-run-1`, utilizando o repositório GitHub `lucasmartinssw/lab3-openshift-app` e a imagem de destino `image-registry.openshift-image-registry.svc:5000/lucas-dev-lab-final/agenda:v1`. As tarefas `clone` e `buildah` foram executadas com sucesso, ambas com status `Succeeded`. O repositório foi clonado no commit `392a235366e78ccd286afc317a82c5eaaac2176e`, e a imagem foi construída e enviada ao registry interno.

### Tarefa 8.5 — Verificação do digest

O resultado `image-digest` foi consultado diretamente no status do PipelineRun. O digest registrado foi `sha256:d22266feb7f71d1b30fcd9d58cae226929fef6c08def42f52784f4966ab6accc`, correspondente ao valor apresentado nos logs da tarefa Buildah. O PipelineRun terminou com status `Succeeded`.

### Tarefa 8.6 — Verificação no console

Foi acessada a perspectiva Developer do console OpenShift, na seção Pipelines, para verificar a execução agenda-run-1. Foi confirmado que o PipelineRun apresentou status Succeeded, com as tarefas clone e buildah concluídas com sucesso. Na aba Logs, foi possível visualizar os registros individuais de cada tarefa, permitindo acompanhar as etapas de clonagem do repositório e construção e publicação da imagem no registry.

### Questão 8.7 (discussão)

Quando um desenvolvedor envia alterações ao repositório por meio de `git push`, um mecanismo de Trigger pode identificar o evento e iniciar automaticamente o processo de integração contínua. O Trigger cria um `PipelineRun`, informando os parâmetros necessários para a execução. A Pipeline realiza o clone do repositório, constrói a imagem utilizando Buildah e publica o resultado no registry. Ao final, o processo registra o digest da imagem, permitindo identificar de forma única a versão construída. Esse fluxo automatiza a integração e a geração de imagens, reduzindo etapas manuais e facilitando a rastreabilidade.

2. Perguntas conceituais
Pergunta 1 — Qual é a diferença entre Task e Pipeline? E entre TaskRun e PipelineRun?
- Task: define uma unidade de trabalho, composta por uma ou mais etapas.
- Pipeline: organiza várias Tasks em uma sequência ou fluxo de execução, definindo dependências e compartilhamento de dados.
- TaskRun: representa a execução individual de uma Task.
- PipelineRun: representa a execução completa de uma Pipeline, acompanhando suas Tasks e resultados.
Pergunta 2 — Para que serve um Result de uma Task e como ele pode ser utilizado por uma Pipeline?

Um Result permite que uma Task disponibilize informações produzidas durante sua execução, como um digest de imagem, uma versão ou um identificador. A Pipeline pode utilizar esse resultado em outras Tasks ou disponibilizá-lo como resultado final da execução. Neste laboratório, utilizamos IMAGE_DIGEST da Task buildah para preencher o resultado image-digest da Pipeline.

Pergunta 3 — Por que as credenciais devem ser vinculadas à ServiceAccount?

Porque as Tasks executadas pela Pipeline utilizam a identidade da ServiceAccount para acessar recursos que exigem autenticação. Vincular as credenciais à ServiceAccount permite que a Pipeline acesse o registry para publicar ou baixar imagens sem inserir usuários e senhas diretamente nos manifestos.

Pergunta 4 — Por que uma Pipeline de CI não deve realizar diretamente a implantação em produção?

Porque a integração contínua deve priorizar a validação, construção e publicação dos artefatos. A implantação em produção deve possuir uma etapa de controle e aprovação, com permissões específicas, testes e verificações de segurança. Essa separação reduz riscos de alterações indevidas e aumenta a confiabilidade do ambiente produtivo.


# Bloco 9 — GitOps e estratégias de deploy

## 9.1 — Instalação e acesso ao Argo CD

Foi identificado o operador OpenShift GitOps versão 1.22.4, com estado `Succeeded`.

O ambiente possui o Argo CD instalado no namespace `openshift-gitops`. Entretanto, não foi possível consultar a Route `openshift-gitops-server`, pois o usuário `lucas.martins` não possui permissão de leitura para o recurso `routes.route.openshift.io` nesse namespace.

A verificação `oc auth can-i get routes -n openshift-gitops` retornou `no`.

**Resultado:** operador instalado, mas acesso à interface e validação do login SSO pendentes de liberação de permissão.

## 9.2 — Associação dos namespaces ao Argo CD

Foram adicionados os seguintes labels:

- `lucas-dev-lab-final`: `argocd.argoproj.io/managed-by=openshift-gitops`
- `lucas-prod`: `argocd.argoproj.io/managed-by=openshift-gitops`

A consulta dos namespaces confirmou a aplicação dos labels e o estado `Active`.

**Resultado:** concluído.

## 9.3 — Preparação do repositório GitOps

Foi utilizado o repositório:

https://github.com/lucasmartinssw/lab3-openshift-config

Foram configurados os overlays de desenvolvimento e produção, substituindo o endereço de imagem genérico pelo registro interno do OpenShift:

`image-registry.openshift-image-registry.svc:5000/lucas-dev-lab-final/agenda`

As configurações foram validadas com `oc kustomize`.

O overlay de desenvolvimento foi configurado com uma réplica, enquanto o de produção foi configurado com três réplicas.

As alterações foram enviadas para a branch `main`.

**Commit:** `0808e6b1a0ddfd9ce4eac1a109653ed336493830`.

**Resultado:** concluído.

## 9.4 — Criação da Application agenda-dev

Foi criado o recurso `Application` chamado `agenda-dev`, no namespace `openshift-gitops`.

Configurações utilizadas:

- Repositório: `lab3-openshift-config`.
- Caminho: `overlays/dev`.
- Namespace de destino: `lucas-dev-lab-final`.
- Política de sincronização automática habilitada.
- `prune: true`.
- `selfHeal: true`.

A Application foi sincronizada com sucesso (`Synced`), e os recursos Service e Route ficaram com estado `Healthy`.

Entretanto, o Deployment `agenda-web` permaneceu com zero réplicas disponíveis. O Pod apresentou o evento `FailedScheduling: Too many pods`, indicando que o nó do cluster não possuía capacidade disponível para agendar novos Pods.

**Resultado:** sincronização concluída, mas aplicação sem disponibilidade devido à limitação de capacidade do cluster.

## 9.5 — Teste do selfHeal

Foi realizada uma alteração manual no Deployment `agenda-web`, aumentando o número de réplicas de uma para quatro:

`oc scale deployment agenda-web --replicas=4 -n lucas-dev-lab-final`

O Argo CD identificou a divergência em relação ao estado definido no Git e iniciou o processo de autorreconciliação.

A consulta posterior confirmou que o Deployment voltou para uma réplica.

O histórico da Application registrou:

- `Auto Heal Attempts Count: 2`.
- `Phase: Succeeded`.
- Estado final da sincronização: `Synced`.

**Resultado:** teste de selfHeal concluído com sucesso. O Argo CD restaurou a configuração declarada no Git.

## 9.6 — Atualização da aplicação para versão 2

Foi atualizado o arquivo `index.html` do repositório da aplicação, alterando a identificação da versão de `versão 1` para `versão 2`.

Repositório:

https://github.com/lucasmartinssw/lab3-openshift-app

A alteração foi enviada para a branch `main`.

**Commit:** `d483b4a`.

Em seguida, foi preparado o arquivo `pipelinerun-agenda-v2.yaml`, utilizando o Pipeline `agenda-pipeline` e a imagem de destino:

`image-registry.openshift-image-registry.svc:5000/lucas-dev-lab-final/agenda:v2`

O PipelineRun `agenda-run-2` foi criado, mas sua execução ficou pendente devido ao limite de Pods do cluster, apresentando o erro `Too many pods`.

**Resultado:** código-fonte v2 publicado no GitHub; geração e publicação da imagem pendentes por limitação de infraestrutura. O digest da imagem v2 ainda não foi obtido.

## 9.7 — Configuração do ambiente de produção e promoção da versão

Foi criada a Application `agenda-prod`, com as seguintes configurações:

- Repositório: `lab3-openshift-config`.
- Caminho: `overlays/prod`.
- Namespace de destino: `lucas-prod`.
- Imagem configurada: `agenda:v1`.
- Réplicas desejadas: três.
- Sincronização automática, com `prune` e `selfHeal` habilitados.

A operação de sincronização terminou com `Succeeded`, e a Application apresentou estado `Synced`.

O Service e a Route ficaram `Healthy`. Entretanto, os três Pods do Deployment permaneceram `Pending`, com o evento `FailedScheduling: Too many pods`.

Posteriormente, foi criada a branch `promocao-v2` no repositório de configuração. O arquivo `overlays/prod/kustomization.yaml` foi alterado para utilizar a tag `v2`, preservando as três réplicas.

A renderização com `oc kustomize overlays/prod` confirmou a imagem `agenda:v2` e três réplicas.

A branch `promocao-v2` foi enviada ao GitHub. O Pull Request foi preparado para revisão e promoção da versão, mas o merge não foi realizado, pois a imagem v2 ainda não foi publicada no registro.

**Resultado:** Application de produção criada e sincronizada com v1. Configuração de promoção para v2 preparada e branch publicada; merge pendente.

## 9.8 — Estratégia de rollback

O rollback por meio do Git é preferível ao rollback exclusivamente manual porque mantém o histórico das alterações, permite auditoria e possibilita identificar exatamente qual versão deve ser restaurada.

Em uma estratégia GitOps, o Git representa o estado desejado da aplicação. Assim, ao reverter um commit ou realizar uma alteração revisada no repositório, o Argo CD pode sincronizar novamente o ambiente com a configuração anterior.

O rollback manual pode ser temporário, pois o `selfHeal` pode restaurar a configuração definida no Git.

**Resultado:** conceito compreendido; execução prática pendente.

## 9.9 — Rollback manual no ambiente de desenvolvimento

A atividade prevê utilizar o comando `oc rollout undo` para reverter uma implantação do Deployment.

Entretanto, essa etapa ainda não foi executada, pois depende da conclusão da atualização para a versão v2.

## 9.10 — Estratégia Canary

Foi criado o arquivo `canary-agenda.yaml` no repositório `lab3-openshift-config`, sem aplicá-lo no cluster. A Route chamada `agenda-web` distribui 80% do tráfego para o Service `agenda-web` e 20% para o Service `agenda-web-v2`. Os pesos somam 100 e o YAML foi validado com `oc apply --dry-run=client`.

---

## Considerações finais

As configurações de GitOps foram preparadas e as Applications de desenvolvimento e produção foram sincronizadas com sucesso.

O teste de autorreconciliação (`selfHeal`) também foi realizado com sucesso, demonstrando que alterações manuais no cluster podem ser revertidas para o estado declarado no Git.

A principal dificuldade encontrada foi a limitação de capacidade do cluster OpenShift, que impediu o agendamento de Pods e a execução do Pipeline necessário para gerar a imagem v2.

Por esse motivo, a promoção da versão para produção, os testes de rollback e a configuração prática do Canary permanecem pendentes.

1. O que acontece quando um recurso é alterado manualmente no cluster?
O Argo CD identifica a divergência entre o estado real e o estado desejado no Git. Com selfHeal habilitado, tenta restaurar automaticamente a configuração declarada no repositório.

2. Qual a diferença entre prune e selfHeal?
prune remove do cluster recursos que foram excluídos do Git. selfHeal corrige alterações manuais feitas no cluster que divergem da configuração do Git.

3. Por que o rollback via Git é preferível ao rollback manual?
Porque mantém histórico, rastreabilidade, auditoria e permite reproduzir a versão anterior. Além disso, evita conflitos com a reconciliação automática do Argo CD.

4. Qual a diferença entre RollingUpdate e Recreate?
RollingUpdate substitui gradualmente os Pods, mantendo a aplicação disponível durante a atualização, quando há capacidade suficiente. Recreate encerra as instâncias antigas antes de criar as novas, podendo causar indisponibilidade temporária.


### Validação atualizada do ambiente GitOps

Após autenticar novamente a CLI `oc` como `lucas.martins`, foi confirmado que a Application `agenda-dev` estava `Synced/Healthy` e a Application `agenda-prod` estava `Synced/Degraded`. A versão `v2` não ficou disponível no registry interno, pois a execução `agenda-run-2` havia terminado em `PipelineRunTimeout`.

A consulta ao ImageStream `lucas-dev-lab-final/agenda` confirmou apenas a tag `v1`, apontando para o digest `sha256:d22266feb7f71d1b30fcd9d58cae226929fef6c08def42f52784f4966ab6accc`. Portanto, a promoção completa da versão `v2`, o rollback pelo Git e a reversão manual não puderam ser validados com uma imagem `v2` real.

O repositório `lab3-openshift-config` já possui a branch `promocao-v2` com o overlay de produção configurado para `v2`. O arquivo `canary-agenda.yaml` foi criado no repositório sem aplicação no cluster, com a Route `agenda-web` configurada para `agenda-web` com peso `80` e `agenda-web-v2` com peso `20`.

## Registro final da entrega Git

- Repositório da aplicação: `lucasmartinssw/lab3-openshift-app`.
- Commit publicado da versão 2: `d483b4a`.
- Repositório de configuração: `lucasmartinssw/lab3-openshift-config`.
- Commit dos overlays principais: `0808e6b1a0ddfd9ce4eac1a109653ed336493830`.
- Commit da promoção v2 no branch `promocao-v2`: `5be3149`.
- Commit do Canary publicado no branch `promocao-v2`: `a8bc4bb`.
- Arquivo Canary enviado: `canary-agenda.yaml`.

---

## Auditoria de completude do relatório

### Itens completos

- Tarefa 1.1: projeto `lucas-dev-lab-final` registrado como projeto ativo.
- Tarefa 1.2: grupo de API, terminação TLS e tipo de Service registrados.
- Tarefa 1.3: caminhos do Topology, download da CLI e API Explorer registrados.
- Tarefas 2.1 a 2.4: nós, Operators, pools e diferença Node/Machine registrados.
- Tarefas 3.1 a 3.5 e questões: cargas de trabalho e diagnósticos registrados.
- Tarefas 4.1 a 4.4 e questões: permissões, ServiceAccount, UID/SCC e Secret registrados.
- Tarefas 5.1 a 5.3 e 5.4: BuildConfig Docker, gatilhos, digest e escolha S2I/Docker registrados.
- Tarefas 6.1 a 6.4 e questões: Services, Routes, PVC e template registrados.
- Tarefas 7.1 a 7.3 e questões: consumo, Warning, métrica e conceitos registrados.
- Tarefas 8.1 a 8.7 e questões: pipeline v1, digest, console e conceitos registrados quando a informação foi obtida.
- Tarefas 9.2, 9.3, 9.5 e 9.10: labels, overlays, selfHeal e arquivo Canary registrados.
- CH-01, CH-03 e CH-04: estados finais registrados.

### Itens pendentes ou limitados por acesso/capacidade

- Tarefa 7.4: não foram obtidas as três linhas reais dos logs do kubelet por falta de permissão em `nodes/proxy`; a pasta de inspeção foi registrada.
- Tarefa 8.1: os Pods de `openshift-pipelines` não puderam ser confirmados por RBAC; a tarefa ficou limitada.
- Tarefa 9.1: a CLI `argocd` não estava disponível no ambiente e o endereço/login SSO não puderam ser validados. As versões cliente/servidor não foram registradas.
- Tarefa 9.4: a sincronização foi registrada, mas o estado final precisa continuar sendo confirmado em uma execução com capacidade suficiente.
- Tarefa 9.6: o commit v2 foi publicado, porém o PipelineRun v2 terminou por timeout e não existe digest v2 confirmado nem Deployment v2 acessível.
- Tarefa 9.7: não há link confirmado de Pull Request mergeado nem aplicação de produção com três Pods usando a versão v2.
- Tarefa 9.8: não existe SHA de commit de reversão executado nem histórico de rollback concluído.
- Tarefa 9.9: o comando `oc rollout undo` não foi executado com uma versão v2 real.
- CH-02: não resolvido ao final; a Route manteve `503` devido ao problema de inicialização do Pod web.

### Situação final

O relatório está completo para os itens efetivamente executados e registra claramente os bloqueios reais por RBAC, capacidade do cluster e ausência da imagem v2. Não está completo como aceite integral do laboratório, pois as tarefas dependentes da imagem v2, do Argo CD CLI, do kubelet e da conclusão do CH-02 não foram validadas com sucesso.