# Instalação 

Depende da forma como você pretende usar o JFrog. Existem duas opções principais:

### 1. JFrog SaaS (na nuvem)

Você **não precisa instalar nada**.

A JFrog hospeda a plataforma, e você acessa tudo pelo navegador. Basta criar uma conta e configurar seus pipelines para publicar e consumir artefatos.

**Vantagens:**

* Sem manutenção de infraestrutura.
* Atualizações automáticas.
* Alta disponibilidade gerenciada pela JFrog.

É uma boa opção para equipes que não têm restrições de manter os artefatos em ambiente próprio.

---

### 2. JFrog Self-Hosted (instalado pela empresa)

Nesse caso, **sim**, o JFrog é instalado em um servidor ou em um ambiente de contêineres.

Ele pode ser executado em:

* Servidor físico
* Máquina virtual
* Docker
* Kubernetes
* Provedores de nuvem como AWS, Azure ou Google Cloud

Por exemplo, usando Docker:

```bash
docker run -d \
  --name artifactory \
  -p 8082:8082 \
  releases-docker.jfrog.io/jfrog/artifactory-oss
```

Em ambientes corporativos, normalmente a instalação envolve:

* Banco de dados (como PostgreSQL)
* Armazenamento para os artefatos (disco local, NFS ou armazenamento em nuvem, como Amazon S3)
* Proxy reverso (como Nginx)
* Certificados HTTPS
* Integração com LDAP ou Active Directory para autenticação

---

### Quando escolher cada opção?

**SaaS**

* Equipes pequenas ou médias.
* Empresas que preferem reduzir a gestão de infraestrutura.
* Não há restrições para armazenar artefatos na nuvem.

**Self-hosted**

* Empresas com requisitos de segurança ou conformidade que exigem manter os dados internamente.
* Ambientes isolados da internet.
* Organizações que precisam de maior controle sobre infraestrutura, armazenamento e integrações.

---

### Exemplo de arquitetura

Em uma empresa que utiliza GitLab e Jenkins, o fluxo pode ser:

```
Desenvolvedor
      │
      ▼
GitLab (código-fonte)
      │
      ▼
Pipeline CI/CD
      │
      ▼
JFrog Artifactory (servidor interno)
      │
      ├── Imagens Docker
      ├── Pacotes Maven
      ├── Pacotes npm
      └── Outros artefatos
      │
      ▼
Servidores ou Kubernetes fazem o deploy
```

Nesse cenário, o JFrog funciona como um repositório central de artefatos para toda a organização, servindo de ponto único para armazenar e distribuir os binários produzidos pelos pipelines.
