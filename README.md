# JFrog

O **JFrog** é uma plataforma para gerenciamento, armazenamento, distribuição e segurança de artefatos de software ao longo do ciclo de desenvolvimento. Ele é muito utilizado em práticas de **DevOps** e **CI/CD** para centralizar os arquivos gerados durante a construção de aplicações.

Um **artefato** é qualquer arquivo produzido no processo de desenvolvimento, como:

* Bibliotecas (`.jar`, `.dll`)
* Pacotes (`.deb`, `.rpm`, `.npm`)
* Imagens Docker
* Arquivos Python (`.whl`)
* Binários compilados
* Arquivos ZIP e TAR
* Pacotes NuGet, Maven, Gradle, entre outros

### Principais componentes do JFrog

* **JFrog Artifactory**: é o repositório de artefatos. Funciona como um "Git para binários", armazenando e gerenciando pacotes de diferentes tecnologias.
* **JFrog Xray**: analisa artefatos em busca de vulnerabilidades de segurança, licenças e dependências problemáticas.
* **JFrog Distribution**: distribui artefatos para diferentes ambientes ou regiões.
* **JFrog Pipelines**: ferramenta para criação e execução de pipelines de CI/CD.

### Exemplo de uso

Imagine que uma equipe desenvolve uma aplicação Java usando Maven:

1. O desenvolvedor faz um `git push`.
2. O pipeline de CI é executado (por exemplo, no Jenkins, GitLab CI ou GitHub Actions).
3. O Maven gera um arquivo `app-1.0.jar`.
4. Esse arquivo é publicado no **Artifactory**.
5. Os ambientes de teste, homologação e produção baixam exatamente esse mesmo arquivo do Artifactory.

Assim, evita-se recompilar o projeto para cada ambiente, garantindo que todos utilizem o mesmo binário.

### Exemplo com Docker

Em vez de enviar imagens para o Docker Hub, uma empresa pode usar o Artifactory como registro privado:

```text
docker build -t empresa/app:1.0 .
docker push artifactory.empresa.com/docker/app:1.0
```

Depois, qualquer servidor autorizado pode fazer:

```text
docker pull artifactory.empresa.com/docker/app:1.0
```

### Integrações

O JFrog integra-se com diversas ferramentas, como:

* GitHub
* GitLab
* Bitbucket
* Jenkins
* Azure DevOps
* Maven
* Gradle
* npm
* Docker
* Kubernetes
* Terraform

### Benefícios

* Centraliza todos os artefatos da empresa.
* Evita dependência de repositórios públicos durante builds.
* Controla versões de binários e pacotes.
* Permite rastrear quem publicou cada artefato.
* Realiza análise de vulnerabilidades com o Xray.
* Facilita a promoção de versões entre ambientes (desenvolvimento, homologação e produção).

### Relação entre Git, GitLab e JFrog

Cada ferramenta tem um papel diferente:

| Ferramenta        | Função                                                                  |
| ----------------- | ----------------------------------------------------------------------- |
| Git               | Controle de versão do código-fonte.                                     |
| GitHub/GitLab     | Hospedagem de repositórios Git e colaboração entre desenvolvedores.     |
| JFrog Artifactory | Armazenamento e gerenciamento dos artefatos gerados a partir do código. |

Em um fluxo típico:

1. O código é armazenado no GitHub ou GitLab.
2. Um pipeline de CI/CD compila o projeto.
3. Os artefatos gerados são enviados ao JFrog Artifactory.
4. Os ambientes de implantação obtêm esses artefatos do Artifactory para realizar o deploy.

Em resumo, **GitHub/GitLab gerenciam o código-fonte**, enquanto o **JFrog gerencia os binários e pacotes produzidos a partir desse código**, desempenhando um papel central na distribuição e no controle de versões dos artefatos de software.
