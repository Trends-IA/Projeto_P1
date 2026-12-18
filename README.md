# FC-UEM Assistente

**Projecto P1 --- Análise de viabilidade para um caso real**

> Documento de contextualização e orientação do projecto.\
> Estado: fase inicial de organização e concepção.

## 1. Identificação do projecto

-   **Nome:** FC-UEM Assistente
-   **Instituição de referência:** Faculdade de Ciências da Universidade
    Eduardo Mondlane (FC/UEM), Moçambique
-   **Área:** Inteligência Artificial aplicada à orientação académica no
    ensino superior
-   **Tipo de trabalho:** análise de viabilidade apoiada por
    investigação documental e experimentação com um pequeno protótipo em
    Python
-   **Público-alvo considerado:** candidatos aos cursos de licenciatura
    e, quando pertinente, seus encarregados de educação

## 2. Contextualização

Os candidatos ao ensino superior necessitam de consultar e compreender
informações sobre os cursos disponíveis, os departamentos, os critérios
de ingresso e os procedimentos de candidatura. Essas informações podem
estar distribuídas por editais, páginas institucionais, catálogos e
outros documentos.

Neste contexto, coloca-se a possibilidade de utilizar modelos de
linguagem (LLM) para facilitar a consulta e a compreensão dessas
informações. Contudo, a utilização de IA não deve ser considerada
necessária ou vantajosa à partida. É preciso investigar se oferece
benefícios concretos em relação a alternativas mais simples, como
páginas institucionais, perguntas frequentes, pesquisa documental ou
chatbots baseados em regras.

O projecto combina, por isso, análise teórica e documental com
experimentação prática. Será desenvolvido um protótipo de pequena
dimensão para observar o comportamento das diferentes abordagens,
identificar limitações e recolher evidências que sustentem uma
recomendação técnica.

## 3. Problema de investigação

Pretende-se estudar como melhorar o acesso, a compreensão e a consulta
de informações académicas sobre cursos, departamentos e critérios de
ingresso na Faculdade de Ciências da UEM, avaliando se a utilização de
modelos de linguagem é adequada e em que condições poderá acrescentar
valor.

### Pergunta de investigação

**Em que medida a utilização de modelos de linguagem, apoiados por
documentos institucionais da Faculdade de Ciências da UEM, pode melhorar
o acesso, a compreensão e a precisão das informações sobre cursos,
departamentos e critérios de ingresso, quando comparada com mecanismos
convencionais de pesquisa e consulta?**

## 4. Objectivo geral

Analisar a viabilidade da utilização de modelos de linguagem no apoio à
orientação académica de candidatos aos cursos de licenciatura da
Faculdade de Ciências da UEM, através da análise documental, da
comparação com alternativas tecnológicas e da avaliação experimental de
um pequeno protótipo.

### Objectivos específicos

1.  Identificar e analisar fontes institucionais relevantes sobre
    cursos, departamentos, critérios de ingresso e procedimentos de
    candidatura.
2.  Caracterizar as necessidades de informação que o assistente pretende
    apoiar.
3.  Identificar alternativas tecnológicas com e sem modelos de
    linguagem.
4.  Conceber e desenvolver um protótipo experimental de pequena dimensão
    em Python.
5.  Definir casos de teste e critérios para avaliar a qualidade das
    respostas.
6.  Comparar os resultados das diferentes abordagens, identificando
    erros, limitações e situações que exigem intervenção humana.
7.  Analisar riscos técnicos, éticos, legais e operacionais.
8.  Formular uma recomendação fundamentada sobre a utilização,
    utilização condicionada ou não utilização de IA neste contexto.

## 5. Âmbito funcional

O estudo concentra-se inicialmente em informações relativas aos cursos
de licenciatura.

As funcionalidades a explorar no protótipo são:

-   **Consulta de cursos:** localizar e apresentar informações
    documentadas sobre cursos.
-   **Comparação de cursos:** apresentar semelhanças e diferenças
    sustentadas pelas fontes disponíveis.
-   **Tratamento de perguntas:** interpretar perguntas em linguagem
    natural, identificar ambiguidades, reconhecer falta de informação e
    encaminhar questões que necessitem de confirmação humana.

Os critérios de ingresso, as disciplinas de exame, as ponderações, os
prazos e os procedimentos de candidatura poderão integrar os casos de
teste. Contudo, o protótipo não deverá decidir admissibilidade,
elegibilidade, equivalências ou resultados individuais de candidatura.

## 6. Alternativas tecnológicas a analisar

A investigação deverá comparar diferentes formas de responder às
necessidades identificadas:

1.  **Pesquisa convencional:** pesquisa por palavras-chave em páginas ou
    documentos.
2.  **FAQ estruturado:** conjunto de perguntas frequentes e respostas
    previamente validadas.
3.  **Chatbot baseado em regras:** fluxos de diálogo e respostas
    predefinidas.
4.  **LLM sem documentos de referência:** modelo de linguagem a
    responder sem contexto documental institucional.
5.  **LLM com documentos de referência:** modelo recebe excertos
    documentais relevantes para fundamentar a resposta.
6.  **LLM com recuperação aumentada de informação (RAG):** mecanismo que
    procura automaticamente excertos relevantes nos documentos e os
    fornece ao modelo.

Não se pretende construir seis plataformas completas. As alternativas
poderão ser avaliadas por implementações simples, scripts ou
experiências controladas. A comparação deverá considerar, entre outros
aspectos, precisão, clareza, rastreabilidade das fontes, actualização,
custo, complexidade, privacidade e manutenção.

## 7. Metodologia de trabalho

O projecto seguirá uma abordagem de análise de viabilidade apoiada por
experimentação.

### 7.1. Análise documental

Identificar, recolher e caracterizar documentos institucionais
relevantes. Para cada fonte, registar, sempre que possível, título,
entidade responsável, origem, ano, versão e validade.

### 7.2. Preparação dos testes

Definir perguntas representativas, incluindo perguntas directas,
comparativas, ambíguas, incompletas, fora do âmbito e relacionadas com
informação não disponível.

### 7.3. Desenvolvimento experimental

Construir uma interface web simples em Python, utilizando Streamlit como
tecnologia inicial. A interface deverá permitir submeter uma pergunta e
comparar a pesquisa convencional com respostas geradas por diferentes
configurações de LLM.

### 7.4. Avaliação

Avaliar as respostas com critérios explícitos, tais como:

-   precisão factual;
-   relevância;
-   clareza;
-   completude;
-   ausência de informação inventada;
-   fundamentação documental;
-   tratamento da incerteza;
-   encaminhamento correcto para intervenção humana.

Os erros críticos deverão ser registados separadamente e não poderão ser
ocultados por uma pontuação média global.

### 7.5. Análise de riscos e recomendação

Analisar riscos técnicos, éticos, legais, de privacidade, segurança,
manutenção e dependência de fornecedores. A recomendação final deverá
decorrer das evidências recolhidas e poderá concluir que determinadas
funcionalidades devem usar IA com supervisão, outras devem recorrer a
soluções convencionais e algumas não devem ser automatizadas.

## 8. Protótipo experimental

O protótipo, designado **FC-UEM Assistente**, terá dimensão reduzida e
será utilizado como instrumento de investigação, não como serviço
institucional pronto para utilização pública.

### Funcionalidades iniciais previstas

-   interface para introdução de perguntas;
-   selecção da abordagem experimental;
-   pesquisa textual convencional;
-   integração com um modelo de linguagem através de API, caso seja
    confirmada como opção adequada;
-   apresentação da resposta e das fontes ou excertos utilizados;
-   indicação de informação não confirmada e necessidade de
    encaminhamento;
-   registo dos casos de teste e dos resultados.

### Tecnologias inicialmente consideradas

-   **Python:** linguagem de programação;
-   **Streamlit:** interface web experimental;
-   **Pandas:** organização e análise dos resultados;
-   **CSV/JSON:** registo de casos de teste e avaliações;
-   **PDF e documentos institucionais:** fontes de informação;
-   **API de LLM:** a seleccionar e avaliar durante o projecto.

A escolha tecnológica poderá ser revista com base nos requisitos,
custos, privacidade, disponibilidade e resultados dos testes.

## 9. Princípios e limites

O desenvolvimento e a avaliação deverão respeitar os seguintes
princípios:

-   Utilizar documentos identificáveis e, sempre que possível, oficiais
    e actualizados.
-   Distinguir claramente informação confirmada, informação não
    encontrada e informação contraditória.
-   Não permitir que o modelo invente cursos, disciplinas, critérios ou
    prazos.
-   Não utilizar dados pessoais reais de candidatos ou estudantes nos
    testes.
-   Não automatizar decisões de admissão, elegibilidade ou equivalência.
-   Encaminhar para confirmação humana as questões individuais,
    administrativas ou não sustentadas pelas fontes.
-   Identificar a interface como protótipo experimental, não como
    serviço oficial da UEM.
-   Antes de qualquer utilização com público real, exigir avaliação e
    autorização institucional, técnica e jurídica adequadas.

## 10. Plano de trabalho indicativo

  -----------------------------------------------------------------------
  Período                             Actividades principais
  ----------------------------------- -----------------------------------
  Semana 1                            Delimitação do problema, análise
                                      inicial de fontes e desenho dos
                                      testes

  Semana 2                            Estrutura do projecto, interface
                                      Streamlit e pesquisa convencional

  Semana 3                            Integração experimental do LLM e
                                      comparação de configurações

  Semana 4                            Execução dos testes, avaliação e
                                      análise de riscos

  Semana 5                            Consolidação dos resultados e
                                      elaboração da recomendação técnica
  -----------------------------------------------------------------------

O calendário é indicativo e deverá ser ajustado ao progresso efectivo e
às exigências da actividade P1.

## 11. Resultados esperados

Espera-se produzir:

1.  Uma caracterização documentada do problema e das fontes de
    informação.
2.  Um protótipo experimental local de pequena dimensão.
3.  Um conjunto organizado de perguntas e casos de teste.
4.  Resultados comparativos entre pesquisa convencional e abordagens
    baseadas em LLM.
5.  Uma avaliação das respostas, limitações e erros críticos.
6.  Uma análise de riscos e medidas de mitigação.
7.  Uma recomendação técnica fundamentada sobre onde, como e sob que
    condições a IA poderá ou não ser utilizada.

## 12. Estado actual e próximos passos

O projecto encontra-se na fase inicial de organização e concepção. A
pasta principal `Projeto_P1` foi criada e existe uma subpasta `base` que
contém materiais preliminares da ideia.

Próximos passos:

1.  Rever e organizar os materiais já existentes na pasta `base`.
2.  Confirmar a delimitação funcional e a pergunta de investigação.
3.  Identificar e catalogar as fontes institucionais disponíveis.
4.  Definir os primeiros casos de teste.
5.  Preparar o ambiente Python e desenvolver a interface inicial.
6.  Implementar a comparação entre pesquisa convencional e LLM.

**Nota:** este README é um documento vivo de contextualização. Deve ser
actualizado quando o âmbito, as decisões técnicas, as fontes, os testes
ou os resultados forem confirmados. Não devem ser registados como
executados testes que ainda não foram realizados, nem como validadas
informações institucionais que ainda não foram verificadas.

**13. Orientações de execução do P1**
De acordo com as orientações gerais da actividade:
- O projecto é individual.
- A duração prevista é de 4 a 5 semanas.
- Deve ser consultado o curso “Orientações gerais e convenções”, respeitando as instruções nele apresentadas.
- As secções e etapas do projecto devem ser seguidas na ordem estabelecida pela coordenação.
- É necessário acompanhar regularmente os comunicados e os prazos publicados pela coordenação.
- No início do projecto, deve ser realizada a actividade “Registro inicial do repositório”, informando o endereço público do repositório no GitHub.
**Repositório GitHub**
O código, a documentação técnica e os materiais de trabalho do projecto serão organizados num repositório GitHub público, respeitando as orientações do curso.
**-URL do repositório:** [A preencher após a criação do repositório]
**-Actividade de registo inicial:** pendente de submissão.
Antes de publicar o repositório, verificar se não contém chaves de API, palavras-passe, tokens, dados pessoais ou documentos institucionais de acesso restrito. As credenciais devem ser guardadas localmente em variáveis de ambiente e excluídas do controlo de versão.
