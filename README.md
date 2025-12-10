# GitLab CI #2: Variáveis na prática — escopos, segredos e sobrescrita

Este repositório contém o código e configurações da **Aula 2** do curso **Pipelines no GitLab: Do Zero ao Deploy**.

## 📺 Sobre o Curso

Este projeto faz parte do curso completo sobre GitLab CI/CD disponível no YouTube:

- **Playlist Completa**: [Pipelines no GitLab: Do Zero ao Deploy](https://www.youtube.com/playlist?list=PLK0fVySRgvBnhMsFpWc74QJEMK4wNJ0U-)
- **Vídeo da Aula 2**: [Assistir Aula 2](https://www.youtube.com/watch?v=T90kV3Pyfh4)

## 📝 Conteúdo da Aula 2

Nesta aula, você aprenderá sobre variáveis no GitLab CI/CD:

- **01:07** - Explicando variáveis e escopos
- **04:14** - Sobrescrevendo variáveis
- **05:07** - Explicando atributos de uma variável
- **09:40** - Sobrescrevendo variáveis em runtime
- **05:13** - Definindo descrição e valores de variáveis globais
- **12:33** - Passando variáveis entre jobs
- **15:37** - Definindo rules simples em um job
- **17:21** - Mostrando valores mascarados na CI
- **18:16** - Inputs: variáveis e tipos

## 🚀 Como Usar

Para testar cada tópico abordado na aula, siga os passos:

### 1. Escolha o arquivo que deseja testar

Cada arquivo `.yml` neste repositório representa um tópico específico da aula:

```
01-variaveis-e-escopos.yml
02-sobrescrevendo-variaveis.yml
03-atributos-de-variavel.yml
04-sobrescrevendo-runtime.yml
05-descricao-valores-globais.yml
06-passando-variaveis-entre-jobs.yml
07-rules-simples.yml
08-valores-mascarados.yml
09-inputs-variaveis-tipos.yml
```

### 2. Importe o arquivo no `.gitlab-ci.yml`

Abra o arquivo `.gitlab-ci.yml` e **descomente** a linha correspondente ao arquivo que deseja testar. Todos os imports já estão preparados e comentados no arquivo.

**Exemplo:**

```yaml
# Para testar variáveis e escopos, descomente a linha abaixo:
include:
  - local: '01-variaveis-e-escopos.yml'

# E comente as outras para evitar conflitos
```

### 3. Faça commit e push

Após descomentar o import desejado:

```bash
git add .gitlab-ci.yml
git commit -m "test: testando variáveis e escopos"
git push
```

### 4. Acompanhe a execução no GitLab

Acesse a página de **CI/CD > Pipelines** do seu projeto no GitLab e veja o pipeline em execução!

## ⚠️ Observações Importantes

- **Teste um arquivo por vez**: Descomente apenas um import de cada vez para evitar conflitos
- **Variáveis mascaradas** (arquivo 08): Configure as variáveis `SENHA` e `SENHA_DOIS` em **Settings > CI/CD > Variables** e marque como **Masked**
- **Variáveis runtime** (arquivo 04): Execute o pipeline manualmente e defina a variável `OUTRONOME` na interface
- **Inputs** (arquivo 09): Inputs funcionam melhor quando o arquivo é usado como componente reutilizável

## 💬 Dúvidas e Suporte

Tem alguma dúvida sobre o conteúdo da aula ou encontrou algum problema?

**Abra uma [Issue](https://gitlab.com/codeinloop/pipelines-no-gitlab-do-zero-ao-deploy/aula2/-/issues/new)** neste repositório! Estamos aqui para ajudar você a aprender e evoluir no uso de pipelines no GitLab.

## 🔗 Links Úteis

- [Documentação Oficial do GitLab CI/CD](https://docs.gitlab.com/ee/ci/)
- [GitLab CI/CD Variables](https://docs.gitlab.com/ee/ci/variables/)
- [GitLab CI/CD Rules](https://docs.gitlab.com/ee/ci/yaml/#rules)
- [GitLab CI/CD Inputs](https://docs.gitlab.com/ee/ci/yaml/inputs.html)

## 📂 Estrutura do Projeto

```
aula2/
├── .gitlab-ci.yml                      # Arquivo principal com imports comentados
├── 01-variaveis-e-escopos.yml         # Variáveis e escopos
├── 02-sobrescrevendo-variaveis.yml    # Sobrescrevendo variáveis
├── 03-atributos-de-variavel.yml       # Atributos de variáveis
├── 04-sobrescrevendo-runtime.yml      # Sobrescrita em runtime
├── 05-descricao-valores-globais.yml   # Descrição e valores globais
├── 06-passando-variaveis-entre-jobs.yml # Passando variáveis entre jobs
├── 07-rules-simples.yml               # Rules simples
├── 08-valores-mascarados.yml          # Valores mascarados
├── 09-inputs-variaveis-tipos.yml      # Inputs e tipos
├── ARQUIVOS-GERADOS.md                # Documentação dos arquivos
└── README.md                          # Este arquivo
```

---

💡 **Dica**: Acompanhe a playlist completa para dominar pipelines no GitLab do zero ao deploy!
