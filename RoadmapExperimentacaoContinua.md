# Sumário
[1. Roadmap do DevOps para experimentação contínua](#1-roadmap-do-devops-para-experimentação-contínua)

[2. Estudo teste A/B](#2-estudo-teste-ab)

[3. Comentários sobre a leitura dos papers](#3-comentários-sobre-a-leitura-dos-papers)


----------------------------------------------------------------------

# 1. Roadmap do DevOps para experimentação contínua

- 1.1 Investigar ferramenta para realizar teste estatístico (Rancher 2, lib Stats Python, R....?)
- 1.2 Organizar repo para Experimentação Contínua
  * (a partir do proximo ciclo vamos começar a participar do planning da equipe. Ex: Quebrar issue (Primeira ação) e estrutura de diretório)
- 2. Investigar como redirecionar o usuário para as diferentes versões? Numa mesma URL.
  * (com planout isto não é necessário)
- 3. Investigar como aletatorizar a amostra de usuários (sessão ativa na internet)
  * (com o planout isto já tá resolvido, ele faz esse balenceamento)
- 4. Como coletar os dados de usuários acessando versão X e versão Y, diferenciar os acessos de cada versao para possibilitar análise de cada subgrupo.
  * (planout toma conta disso)
- 5. Estudo de ferramentas de coleta de métricas (Prometheus? Piwik, Awstats, Nagios, Icinga, Zabbix .... )
  * (isto será feito após fechar as seguintes questões: rancher2 e test ab)
- 6. Alteração do Pipeline default do Lappis para se adaptar aos diferentes deploys
  * (Após o final do ciclo, decidir se haverá a necessidade de instalação de uma nova ferramenta, a qual faça uma mínima alteração no ciclo de vida do pipeline)
- 7.1 Investigar infra MinC para deploy das diferentes versões
- 7.2 Onde/Como realizar deploy(lappis, minc?)?
- 7.3 Processo de homologacao de de issue (início do pipeline)

- Material de estudo (estatistica descritiva, experimento controlado, continuous devel/experimentation, )
  - Characterizing DevOps by Hearing Multiple Voices
  - Web Engineering - Springer - Capitulo 12 (estatística descritiva)
  - Empirical Practice in Software Engineering
  - Characterizing Experimentation in Continuous Deployment: a Case Study on Bing (MS)
  - The RIGHT model for Continuous Experimentation
  - Devops: A Software Revolution in the Making?
  - Controlled experiments on the web: survey and practical guide
  - [Overlapping Experiment Infrastructure: More, Better, Faster Experimentation (Google)](https://storage.googleapis.com/pub-tools-public-publication-data/pdf/36500.pdf)
  - [PlanOut Language (Facebook)](https://github.com/facebook/planout)
  - Validating Software Metrics: A Spectrum of Philosophies
  - [The Evolution of Continuous Experimentation in Software Product Development (MS)](http://fabijan.info/papers/ICSE17_TheEvolutionOfCE_preprint.pdf)
  - We’re Doing It Live: A Multi-Method Empirical Study on Continuous Experimentation
  - ISO 25010 - Systems and software engineering — Systems and software Quality Requirements and Evaluation (SQuaRE) — System and software quality models
  - [Designing and Deploying Online Field Experiments](https://arxiv.org/pdf/1409.3174v1.pdf)


# 2. Estudo teste A/B

### 2.1. Test A/B

- Entender em qual contexto será utilizado (Quantidade de usuários, tamanho da mudança do projeto, quantas frentes...)

### 2.2. Dados (Complementares)

Dados Qualitativos
- Entende o porque do comportamento do usuário a partir da observação do mesmo

Como medir:
- Qualaroo - Ferramenta para pesquisas pequenas 
- HeatMap - Mapa de calor
    - Engajamento
    - Ações
    - Local de atenção do usuário
    - scroll map
    - Sumo (Exemplo de ferramenta)

Dados quantitativos - ISO 25010 (Qualidade em uso)
- Effectiveness
- Efficiency
- Satisfaction
- Usefulness
- Trust
- Pleasure
- Comfort
- Freedom from risk
- Context coverage

Qualidade em uso é basicamente o resultado de algumas características que se derivam em algumas métricas, tais como:
- Functionality
- Reability
- Usability
- Efficiency 

# 3. Comentários sobre a leitura dos papers

#### 3.1. Paper: The Evolution of Continuous Experimentation in Software Product Development (MS)

Joenio: o paper contribui muito mais com um modelo para evolução da experimentação contínua do que com um modelo para aplicar ou iniciar na experimentação contínua, é muito útil para guiar como montar equipes, distribuir responsabilidades, como evolui os papeis da cada participante dentro de uma equipe multi-disciplinar de experimentação.

Guilherme: Colaboração para uma noção geral de como funciona uma evolução da experimentação contínua, percebendo como foi implantado nas grandes empresas (MS), baby steps. Há uma contribuição geral com a organização e estruturação dos times e das responsabilidades das pessoas. 