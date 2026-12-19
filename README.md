# UEM Assistente

**Projecto P1 — Análise de viabilidade para um caso real**

> Documento de contextualização, planeamento e orientação do projecto.
> **Estado:** fase de levantamento documental e concepção experimental.

---

## 1. Identificação do projecto

| Elemento | Descrição |
|---|---|
| Nome | UEM Assistente |
| Instituição de referência | Universidade Eduardo Mondlane (UEM), Moçambique |
| Área | Inteligência Artificial aplicada à orientação académica e à consulta de informações institucionais |
| Tipo de trabalho | Análise de viabilidade apoiada por investigação documental e experimentação com um pequeno protótipo em Python |
| Público-alvo | Candidatos ao ensino superior, estudantes e, quando pertinente, encarregados de educação |
| Duração prevista | 4 a 5 semanas |
| Natureza | Projecto individual — P1 |

## 2. Contextualização

A Universidade Eduardo Mondlane (UEM), enquanto instituição de ensino superior, disponibiliza informações sobre os seus cursos, faculdades, escolas superiores, critérios de ingresso, procedimentos de candidatura, regulamentos académicos e serviços institucionais.

Estas informações encontram-se distribuídas por diferentes fontes, nomeadamente editais, regulamentos, páginas institucionais, documentos administrativos e publicações das respectivas unidades orgânicas.

A diversidade de fontes, formatos e períodos de publicação pode dificultar a localização, interpretação e compreensão das informações por parte dos candidatos e estudantes. Além disso, determinadas informações são actualizadas periodicamente, o que exige atenção à sua origem, validade e actualidade.

Neste contexto, coloca-se a possibilidade de utilizar modelos de linguagem (LLM) para facilitar o acesso e a compreensão da informação institucional, através de um agente capaz de interpretar perguntas formuladas em linguagem natural e apresentar respostas fundamentadas em documentos oficiais.

Contudo, a utilização de Inteligência Artificial não deve ser considerada necessária ou vantajosa à partida. É necessário investigar se os modelos de linguagem oferecem benefícios concretos em relação a alternativas mais simples, como páginas institucionais, perguntas frequentes, bases de dados estruturadas, pesquisa documental e chatbots baseados em regras.

O projecto propõe, assim, uma análise de viabilidade que combina investigação documental, comparação de alternativas tecnológicas e experimentação prática. Será desenvolvido um protótipo de pequena dimensão para observar o comportamento das diferentes abordagens, identificar limitações e recolher evidências que sustentem uma recomendação técnica.

## 3. Problema de investigação

A informação académica e institucional da UEM encontra-se distribuída por diferentes documentos, páginas e unidades orgânicas. Essa dispersão pode dificultar a consulta e a compreensão de informações relevantes sobre cursos, critérios de ingresso, procedimentos académicos e serviços universitários.

Surge, assim, a necessidade de investigar se um agente inteligente baseado em modelos de linguagem, apoiado por fontes institucionais verificadas, poderá melhorar o acesso, a interpretação e a consulta dessas informações, sem comprometer a precisão, a actualidade e a confiabilidade das respostas.

### 3.1. Pergunta de investigação

**Em que medida a utilização de um agente inteligente baseado em modelos de linguagem, apoiado por documentos e fontes institucionais da Universidade Eduardo Mondlane, pode melhorar o acesso, a compreensão e a precisão das informações académicas e institucionais, quando comparada com mecanismos convencionais de pesquisa e consulta?**

## 4. Objectivos

### 4.1. Objectivo geral

Analisar a viabilidade da utilização de um agente inteligente baseado em modelos de linguagem para apoiar a orientação académica e a consulta de informações institucionais na Universidade Eduardo Mondlane, através da análise documental, da comparação com alternativas tecnológicas e da avaliação experimental de um pequeno protótipo.

### 4.2. Objectivos específicos

1. Identificar e analisar fontes institucionais relevantes da UEM, incluindo editais, regulamentos e documentos relativos às diferentes unidades orgânicas.
2. Identificar as principais necessidades de informação dos candidatos e estudantes.
3. Organizar e classificar os conteúdos institucionais que poderão integrar uma base de conhecimento experimental.
4. Identificar e comparar alternativas tecnológicas com e sem modelos de linguagem.
5. Conceber e desenvolver um protótipo experimental de pequena dimensão em Python.
6. Definir casos de teste e critérios para avaliar a qualidade, precisão e fundamentação das respostas.
7. Comparar os resultados das diferentes abordagens, identificando erros, limitações e situações que exigem intervenção humana.
8. Analisar riscos técnicos, éticos, legais, operacionais e de privacidade.
9. Formular uma recomendação fundamentada sobre a utilização, utilização condicionada ou não utilização de Inteligência Artificial neste contexto.

## 5. Âmbito funcional

O projecto considera a Universidade Eduardo Mondlane como um todo, abrangendo as suas faculdades, escolas superiores e serviços institucionais.

No entanto, tendo em conta a duração e os objectivos da actividade P1, a avaliação experimental será delimitada a um conjunto de funcionalidades e fontes documentais representativas.

### 5.1. Domínios de informação

- **Estrutura institucional:** faculdades, escolas superiores, departamentos e serviços.
- **Oferta formativa:** cursos de graduação, modalidades e regimes de ensino.
- **Ingresso:** critérios de admissão, disciplinas de exame, ponderações, vagas e requisitos de formação.
- **Candidatura e matrícula:** pré-registo, documentação, prazos, validação e procedimentos.
- **Regulamentos académicos:** regras pedagógicas, créditos, avaliação, inscrição e outros procedimentos.
- **Apoio ao estudante:** bolsas de estudo, isenção e redução de propinas e outros benefícios.
- **Serviços institucionais:** informações sobre serviços e respectivos procedimentos de atendimento.

### 5.2. Funcionalidades a explorar

- **Consulta institucional:** localizar e apresentar informações documentadas sobre a UEM e as suas unidades orgânicas.
- **Consulta de cursos:** identificar cursos, unidades responsáveis, modalidades e critérios de ingresso.
- **Comparação de informações:** apresentar diferenças entre cursos, requisitos e procedimentos, quando sustentadas pelas fontes.
- **Orientação académica:** explicar conceitos e procedimentos descritos nos regulamentos institucionais.
- **Interpretação de perguntas:** compreender perguntas formuladas em linguagem natural e identificar ambiguidades.
- **Gestão da incerteza:** reconhecer informação ausente, desactualizada ou contraditória.
- **Encaminhamento:** indicar quando uma questão exige confirmação junto dos serviços ou responsáveis institucionais.

O protótipo não deverá tomar decisões administrativas ou académicas, determinar admissibilidade, atribuir bolsas, avaliar elegibilidade individual ou substituir os serviços oficiais da Universidade.

## 6. Alternativas tecnológicas a analisar

A investigação deverá comparar diferentes abordagens para responder às necessidades identificadas:

1. **Pesquisa convencional:** pesquisa por palavras-chave em páginas e documentos institucionais.
2. **FAQ estruturado:** conjunto de perguntas frequentes e respostas previamente validadas.
3. **Base de dados estruturada:** organização de informações como cursos, faculdades, vagas e disciplinas de exame em tabelas consultáveis.
4. **Chatbot baseado em regras:** fluxos de diálogo e respostas predefinidas.
5. **LLM sem documentos de referência:** modelo de linguagem que responde sem acesso ao contexto documental institucional.
6. **LLM com documentos de referência:** modelo que recebe excertos documentais relevantes para fundamentar as respostas.
7. **LLM com recuperação aumentada de informação (RAG):** mecanismo que procura automaticamente informação relevante nos documentos e a fornece ao modelo para elaboração da resposta.

Não se pretende construir sete plataformas completas. As alternativas poderão ser avaliadas por implementações simples, scripts ou experiências controladas.

A comparação deverá considerar:

- Precisão factual;
- Clareza e relevância;
- Fundamentação e rastreabilidade das fontes;
- Capacidade de reconhecer informação ausente;
- Facilidade de actualização;
- Custo de implementação e utilização;
- Complexidade técnica;
- Privacidade e segurança;
- Manutenção e dependência de fornecedores;
- Necessidade de intervenção humana.

A investigação deverá determinar quais necessidades podem ser resolvidas por mecanismos convencionais e em quais situações os modelos de linguagem poderão acrescentar valor.

## 7. Metodologia de trabalho

O projecto seguirá uma abordagem de análise de viabilidade apoiada por investigação documental e experimentação.

### 7.1. Levantamento institucional e análise documental

Identificar, recolher e caracterizar documentos oficiais da UEM, considerando a sua origem, entidade responsável, ano, versão, abrangência e actualidade.

As fontes serão organizadas por domínio de informação e unidade orgânica, distinguindo documentos de aplicação geral à Universidade daqueles que se aplicam apenas a determinadas faculdades, escolas ou serviços.

### 7.2. Organização da informação

Extrair e organizar informações relevantes em estruturas adequadas à consulta, como tabelas, ficheiros CSV ou JSON.

A informação deverá preservar a referência documental, o ano e a versão da fonte, permitindo identificar a origem de cada resposta.

### 7.3. Preparação dos testes

Definir perguntas representativas das necessidades de candidatos e estudantes, incluindo:

- Perguntas directas;
- Perguntas comparativas;
- Perguntas que envolvem diferentes unidades orgânicas;
- Perguntas ambíguas ou incompletas;
- Perguntas sobre informações não disponíveis;
- Perguntas relacionadas com documentos desactualizados;
- Perguntas que exigem encaminhamento humano.

### 7.4. Desenvolvimento experimental

Construir uma interface web simples em Python, utilizando Streamlit como tecnologia inicial.

A interface deverá permitir submeter perguntas, seleccionar abordagens experimentais e comparar os resultados da pesquisa convencional com respostas produzidas por diferentes configurações de modelos de linguagem.

### 7.5. Avaliação

Avaliar as respostas com critérios explícitos:

- Precisão factual;
- Relevância;
- Clareza;
- Completude;
- Ausência de informações inventadas;
- Fundamentação documental;
- Tratamento da incerteza;
- Actualidade da informação;
- Encaminhamento correcto para intervenção humana.

Os erros críticos deverão ser registados separadamente e não poderão ser ocultados por uma pontuação média global.

### 7.6. Análise de riscos e recomendação

Analisar riscos técnicos, éticos, legais, de privacidade, segurança, manutenção e dependência de fornecedores.

A recomendação final deverá decorrer das evidências recolhidas e poderá concluir que determinadas funcionalidades devem utilizar IA com supervisão, outras devem recorrer a soluções convencionais e algumas não devem ser automatizadas.

## 8. Protótipo experimental

O protótipo, designado **UEM Assistente**, terá dimensão reduzida e será utilizado como instrumento de investigação, não como serviço institucional pronto para utilização pública.

### 8.1. Funcionalidades iniciais previstas

- Interface para introdução de perguntas;
- Selecção da abordagem experimental;
- Pesquisa textual convencional;
- Consulta de informações estruturadas;
- Integração experimental com um modelo de linguagem através de API, caso seja confirmada como opção adequada;
- Apresentação das respostas e respectivas fontes ou excertos;
- Indicação de informações não confirmadas;
- Encaminhamento de questões que exijam validação humana;
- Registo dos casos de teste e dos resultados.

### 8.2. Tecnologias inicialmente consideradas

| Tecnologia | Finalidade |
|---|---|
| Python | Linguagem de programação |
| Streamlit | Interface web experimental |
| Pandas | Organização e análise dos resultados |
| CSV/JSON | Organização de informações e registo de casos de teste |
| PDF e documentos institucionais | Fontes de informação |
| API de LLM | Integração experimental com modelos de linguagem |

A escolha tecnológica poderá ser revista com base nos requisitos, custos, privacidade, disponibilidade e resultados dos testes.

## 9. Princípios e limites

O desenvolvimento e a avaliação deverão respeitar os seguintes princípios:

- Utilizar documentos identificáveis e, sempre que possível, oficiais e actualizados.
- Distinguir informações de aplicação geral à UEM das informações específicas de cada unidade orgânica.
- Identificar a origem, o ano e a versão dos documentos utilizados.
- Distinguir claramente informação confirmada, informação não encontrada e informação contraditória.
- Não permitir que o modelo invente cursos, disciplinas, critérios, vagas ou prazos.
- Não utilizar dados pessoais reais de candidatos ou estudantes nos testes.
- Não automatizar decisões de admissão, elegibilidade, atribuição de bolsas ou equivalências.
- Encaminhar para confirmação humana questões individuais, administrativas ou não sustentadas pelas fontes.
- Identificar a interface como protótipo experimental, não como serviço oficial da UEM.
- Antes de qualquer utilização com público real, exigir avaliação e autorização institucional, técnica e jurídica adequadas.

## 10. Plano de trabalho indicativo

| Período | Actividades principais |
|---|---|
| Semana 1 | Delimitação do problema, levantamento institucional, análise inicial das fontes e desenho dos testes. |
| Semana 2 | Organização documental, estruturação da informação, interface Streamlit e pesquisa convencional. |
| Semana 3 | Integração experimental do LLM e comparação das abordagens. |
| Semana 4 | Execução dos testes, avaliação das respostas e análise de riscos. |
| Semana 5 | Consolidação dos resultados e elaboração da recomendação técnica. |

O calendário é indicativo e deverá ser ajustado ao progresso efectivo e às exigências da actividade P1.

## 11. Resultados esperados

Espera-se produzir:

1. Uma caracterização documentada das necessidades de informação e das fontes institucionais da UEM.
2. Um inventário organizado dos documentos e conteúdos institucionais relevantes.
3. Uma estrutura experimental de organização e consulta da informação.
4. Um protótipo local de pequena dimensão.
5. Um conjunto organizado de perguntas e casos de teste.
6. Resultados comparativos entre pesquisa convencional e abordagens baseadas em modelos de linguagem.
7. Uma avaliação das respostas, limitações e erros críticos.
8. Uma análise de riscos e respectivas medidas de mitigação.
9. Uma recomendação técnica fundamentada sobre onde, como e sob que condições a Inteligência Artificial poderá ou não ser utilizada na UEM.

## 12. Estado actual e próximos passos

O projecto encontra-se na fase de organização, levantamento documental e consolidação do âmbito institucional.

Já foram identificados documentos relevantes para iniciar a investigação:

| Documento | Ano | Domínio |
|---|---:|---|
| Edital de Admissão da UEM | 2027 | Cursos, vagas, exames e ingresso |
| Documento de candidatura a bolsas de estudo | 2027 | Bolsas e apoio ao estudante |
| Regulamento Pedagógico da UEM | 2020 | Normas e procedimentos académicos |
| Regulamento de Bolsas de Estudo | 2012 | Bolsas, isenção e redução de propinas |

Estes documentos constituem uma primeira amostra das fontes institucionais disponíveis, não representando ainda toda a informação necessária para cobrir a Universidade.

### Próximos passos

1. Actualizar o enquadramento e a documentação do projecto para o âmbito geral da UEM.
2. Organizar o inventário de documentos institucionais já disponíveis.
3. Identificar lacunas documentais e fontes oficiais adicionais.
4. Classificar as informações por domínio e unidade orgânica.
5. Definir os primeiros casos de teste.
6. Preparar o ambiente Python e desenvolver a interface experimental.
7. Implementar a comparação entre pesquisa convencional e abordagens baseadas em LLM.

> **Nota:** este documento é um instrumento de contextualização e orientação do projecto. Deverá ser actualizado quando o âmbito, as decisões técnicas, as fontes, os testes ou os resultados forem confirmados. Não devem ser registados como executados testes que ainda não foram realizados, nem como validadas informações institucionais que ainda não foram verificadas.

## 13. Orientações de execução do P1

De acordo com as orientações gerais da actividade:

- O projecto é individual.
- A duração prevista é de 4 a 5 semanas.
- Deve ser consultado o curso "Orientações gerais e convenções", respeitando as instruções nele apresentadas.
- As secções e etapas do projecto devem ser seguidas na ordem estabelecida pela coordenação.
- É necessário acompanhar regularmente os comunicados e os prazos publicados pela coordenação.
- A actividade inicial de registo do repositório deve ser realizada conforme as orientações do curso.

### Repositório GitHub

O código, a documentação técnica e os materiais de trabalho do projecto serão organizados num repositório GitHub público, respeitando as orientações do curso.

**Repositório:** https://github.com/Trends-IA/Projeto_P1

O repositório já foi criado e o registo inicial foi efectuado.

Antes de publicar novos materiais, verificar se não contêm chaves de API, palavras-passe, tokens, dados pessoais ou documentos institucionais de acesso restrito. As credenciais devem ser guardadas localmente em variáveis de ambiente e excluídas do controlo de versão.