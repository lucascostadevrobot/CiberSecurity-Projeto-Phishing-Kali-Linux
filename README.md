# 🛡️ CyberSecurity — Projeto de Phishing com Kali Linux
<img width="966" height="801" alt="image" src="https://github.com/user-attachments/assets/5d245013-680b-4ef7-93b9-9e55595ae5b0" />


Projeto desenvolvido durante a formação **CyberSecurity Specialist**, com o objetivo de estudar, em um **ambiente controlado e autorizado**, conceitos de **Engenharia Social, Phishing, Segurança da Informação e vetores de ataque**.

> ⚠️ **Aviso de Segurança**
>
> Este projeto foi desenvolvido exclusivamente para fins **educacionais, acadêmicos e de laboratório**.
>
> Todos os testes devem ser realizados somente em ambientes próprios, máquinas virtuais ou sistemas para os quais exista autorização expressa.
>
> **Nenhum serviço real, usuário, sistema corporativo ou dado de terceiros deve ser utilizado nos testes.**
>
> Por questões de segurança e privacidade, este documento **não apresenta endereços IP, credenciais, domínios internos, nomes de máquinas ou outras informações da infraestrutura utilizada no laboratório.**

---

## 🎯 Objetivo do Projeto

O objetivo deste projeto é demonstrar, de forma prática e controlada, como ferramentas utilizadas em testes de segurança podem reproduzir determinados comportamentos associados a ataques de Engenharia Social.

A proposta é compreender:

* 🧠 O conceito de Engenharia Social;
* 🎣 O funcionamento conceitual do Phishing;
* 🌐 A utilização de páginas web em ataques simulados;
* 🔐 Os riscos relacionados à captura de credenciais;
* 🛡️ Como identificar comportamentos suspeitos;
* 🚨 Como organizações podem reduzir a exposição a esse tipo de ameaça;
* 🔎 Como ferramentas de segurança podem ser utilizadas em atividades de conscientização e testes autorizados.

O projeto utiliza o **Kali Linux** como plataforma de laboratório e o **Social-Engineer Toolkit (SET)** como ferramenta de apoio aos experimentos.

---

# 🛠️ 1. Ferramentas utilizadas

### 🐉 Kali Linux

O **Kali Linux** é uma distribuição baseada em Debian voltada para testes de segurança, análise de vulnerabilidades, auditoria e atividades de pesquisa em Cybersecurity.

No projeto, ele funciona como plataforma para execução das ferramentas utilizadas no laboratório.

### 🧰 Social-Engineer Toolkit — SET

O **Social-Engineer Toolkit (SET)** é um framework voltado para testes relacionados à Engenharia Social.

Entre os recursos disponibilizados pelo SET estão diferentes categorias de vetores de ataque, incluindo:

1. 🎣 Spear-Phishing Attack Vectors
2. 🌐 Website Attack Vectors
3. 💾 Infectious Media Generator
4. 🎧 Payload and Listener
5. 📧 Mass Mailer Attack
6. 🔌 Arduino-Based Attack Vector
7. 📡 Wireless Access Point Attack Vector
8. 📱 QRCode Generator Attack Vector
9. 💻 PowerShell Attack Vectors
10. 🧩 Third Party Modules

Neste projeto, o foco está no estudo dos **Website Attack Vectors**, especialmente no conceito de **Credential Harvester**, utilizando exclusivamente um cenário de laboratório.

---

# 🎣 1.1 O que é Phishing?

**Phishing** é uma técnica de Engenharia Social utilizada para induzir uma pessoa a realizar determinada ação a partir de uma comunicação ou recurso que aparenta ser legítimo.

O atacante pode tentar induzir a vítima a:

* acessar uma página;
* abrir um arquivo;
* fornecer informações;
* realizar um pagamento;
* executar determinado programa;
* informar credenciais;
* ou realizar alguma outra ação de interesse do atacante.

O principal elemento do Phishing não está necessariamente em uma vulnerabilidade técnica do sistema, mas na **manipulação do comportamento humano**.

Um exemplo conceitual seria a criação de uma página que visualmente se assemelha a um serviço conhecido e solicita informações de autenticação.

Em um teste de segurança autorizado, essa situação pode ser reproduzida para demonstrar aos usuários **como identificar sinais de uma tentativa de Phishing**.

### 🧠 Engenharia Social

A Engenharia Social explora principalmente fatores humanos, como:

* confiança;
* curiosidade;
* urgência;
* medo;
* autoridade;
* recompensa;
* familiaridade.

Por isso, segurança da informação não depende somente de firewalls, antivírus ou sistemas de detecção.

> **O usuário também faz parte da superfície de ataque de uma organização.**

---

# 💻 1.1.2 Entendendo a tela inicial do SET

Ao iniciar o Social-Engineer Toolkit pelo terminal, o usuário encontra o menu principal da ferramenta.

A interface apresenta diferentes categorias de recursos relacionados a testes de Engenharia Social.

A tela inicial permite selecionar o tipo de experimento que será realizado no ambiente de laboratório.

No contexto deste projeto, a opção de maior interesse é:

```text
2) Social-Engineering Attacks
```

Essa categoria concentra funcionalidades destinadas à simulação de diferentes cenários de Engenharia Social.

A organização do menu permite que o profissional selecione diferentes vetores de teste de acordo com o objetivo da avaliação.

### 🔎 O que podemos observar nessa etapa?

A interface apresenta:

* 🛠️ Categorias de ataques;
* 🎣 Vetores de Engenharia Social;
* 🌐 Recursos relacionados a páginas web;
* 📧 Recursos relacionados a campanhas de e-mail;
* 💻 Recursos relacionados a sistemas Windows;
* 📡 Recursos relacionados a redes sem fio;
* 🧩 Módulos adicionais.

O objetivo deste projeto não é executar ataques contra sistemas reais, mas compreender **como esses vetores podem ser utilizados em uma avaliação de segurança autorizada**.

---

# 🧠 1.1.3 Social-Engineering Attacks

A opção:

```text
2) Social-Engineering Attacks
```

direciona o SET para o conjunto de funcionalidades relacionadas à **Engenharia Social**.

Esse módulo permite estudar diferentes métodos utilizados para simular comportamentos de ataques que exploram principalmente a interação com o usuário.

Entre os cenários disponíveis estão:

### 🎣 Spear-Phishing

Simulação de campanhas direcionadas a determinados usuários ou grupos.

Diferentemente de uma campanha genérica, o Spear-Phishing busca utilizar informações contextualizadas para aumentar a credibilidade da mensagem.

---

### 🌐 Website Attack Vectors

Permite estudar diferentes formas de utilização de páginas web em cenários de Engenharia Social.

Entre os métodos apresentados pelo SET estão:

```text
1) Java Applet Attack Method
2) Metasploit Browser Exploit Method
3) Credential Harvester Attack Method
4) Tabnabbing Attack Method
5) Web Jacking Attack Method
6) Multi-Attack Web Method
7) HTA Attack Method
```

Neste projeto, o estudo foi direcionado ao:

```text
3) Credential Harvester Attack Method
```

---

# 🔐 1.2 Credential Harvester

O **Credential Harvester** é um recurso que demonstra um dos riscos associados a páginas falsas de autenticação.

Em um cenário de laboratório, uma página pode ser utilizada para demonstrar o seguinte fluxo conceitual:

```text
┌─────────────────────┐
│       Usuário       │
└──────────┬──────────┘
           │
           │ Acessa página simulada
           ▼
┌─────────────────────┐
│ Página de laboratório│
│  semelhante a login │
└──────────┬──────────┘
           │
           │ Dados inseridos
           ▼
┌─────────────────────┐
│ Ambiente de teste   │
│     controlado      │
└─────────────────────┘
```

O objetivo educacional é demonstrar que uma página visualmente semelhante a um serviço legítimo **não garante que a página seja confiável**.

### 🛡️ Principal aprendizado

O usuário deve verificar, entre outros elementos:

* endereço do site;
* domínio;
* certificado HTTPS;
* contexto da mensagem;
* remetente;
* solicitações inesperadas;
* erros de ortografia;
* pressão por urgência;
* solicitações incomuns de autenticação.

---

# 🌐 1.3 Website Attack Vectors

Ao selecionar o módulo:

```text
2) Website Attack Vectors
```

o SET apresenta diferentes categorias de ataques baseados em aplicações web.

A ferramenta descreve diferentes métodos de simulação, como:

### 1️⃣ Java Applet Attack Method

Método histórico relacionado à utilização de applets Java em cenários de Engenharia Social.

Atualmente, navegadores modernos possuem diversas restrições relacionadas a esse tipo de tecnologia, tornando o método principalmente relevante para **estudo histórico e compreensão de técnicas antigas de ataque**.

---

### 2️⃣ Metasploit Browser Exploit Method

Relaciona técnicas de exploração de navegadores utilizando recursos do framework Metasploit.

Em um ambiente moderno, o sucesso desse tipo de ataque depende de vulnerabilidades específicas e de versões vulneráveis do software.

No contexto deste projeto, o recurso é tratado como objeto de estudo dentro de um laboratório isolado.

---

### 3️⃣ Credential Harvester Attack Method

É o método utilizado nesta etapa do projeto.

Seu objetivo educacional é demonstrar o risco de páginas falsas de autenticação e a importância da conscientização do usuário.

---

### 4️⃣ Tabnabbing

O Tabnabbing representa uma técnica na qual uma página pode tentar alterar seu conteúdo depois que o usuário muda de aba.

O estudo dessa técnica ajuda a compreender como a confiança visual de uma página pode ser explorada.

---

### 5️⃣ Web Jacking

Técnica que utiliza alterações na interação com links ou elementos da página para tentar induzir o usuário a acessar um destino diferente daquele inicialmente esperado.

---

### 6️⃣ Multi-Attack Web Method

Permite combinar diferentes métodos de teste disponíveis no módulo Web Attack.

Em um projeto acadêmico, esse recurso pode ser utilizado para estudar como diferentes técnicas podem ser apresentadas em uma mesma simulação.

---

### 7️⃣ HTA Attack Method

Relaciona técnicas envolvendo arquivos **HTML Application (HTA)** e recursos do ambiente Windows.

Esse tipo de recurso possui relevância histórica para estudos de segurança envolvendo execução de código e PowerShell.

---

# 🧪 1.4 Selecionando o Credential Harvester

Após selecionar:

```text
3) Credential Harvester Attack Method
```

o SET apresenta diferentes possibilidades de utilização.

A ferramenta permite trabalhar com:

```text
1) Web Templates
2) Site Cloner
3) Custom Import
```

### 📄 Web Templates

Utiliza modelos disponibilizados pela própria ferramenta para demonstrar determinados cenários.

---

### 🌐 Site Cloner

Permite estudar o conceito de clonagem de uma página web para fins de simulação.

Neste projeto, essa funcionalidade deve ser utilizada **somente em ambiente autorizado e controlado**.

O objetivo é compreender como uma página visualmente semelhante pode ser utilizada para demonstrar riscos de Engenharia Social.

---

### 🧩 Custom Import

Permite trabalhar com uma página HTML criada especificamente para o laboratório.

Essa alternativa é particularmente interessante para projetos acadêmicos porque possibilita construir uma **página de treinamento própria**, sem reproduzir serviços reais.

---

# 🧪 1.5 Resultado do experimento

Durante a execução do laboratório, foi realizada uma tentativa de utilização do recurso de clonagem de página.

A ferramenta apresentou uma mensagem indicando que não conseguiu realizar a clonagem da página informada:

```text
[*] Cloning the website...
[*] This could take a little bit...
[-] Error. Unable to clone this specific site.
```

Esse resultado não representa necessariamente uma falha do Kali Linux.

A clonagem depende de fatores como:

* disponibilidade da página;
* conectividade;
* estrutura HTML;
* comportamento da aplicação;
* mecanismos de proteção;
* compatibilidade da página com o método utilizado.

Além disso, páginas modernas podem utilizar mecanismos que dificultam ou impedem esse tipo de operação.

---

# 🔍 1.6 Análise de Segurança

O resultado do experimento demonstra um ponto importante:

> **Ferramentas de segurança não garantem que determinado vetor funcionará contra qualquer aplicação.**

A efetividade de uma técnica depende do ambiente, da arquitetura da aplicação, das proteções existentes e das condições do laboratório.

Do ponto de vista defensivo, isso reforça a importância de utilizar múltiplas camadas de proteção.

### 🛡️ Controles defensivos

Uma organização pode reduzir os riscos de Phishing utilizando:

* 🔐 MFA — autenticação multifator;
* 📧 filtros de e-mail;
* 🧠 treinamento de usuários;
* 🌐 filtragem de URLs;
* 🔎 monitoramento de domínios;
* 🛡️ EDR/XDR;
* 🚨 SIEM;
* 📊 análise de logs;
* 🔒 políticas de autenticação;
* 🎣 campanhas periódicas de conscientização;
* 📋 políticas de resposta a incidentes.

---

# 🧩 1.7 Fluxo geral do laboratório

O projeto pode ser representado pelo seguinte fluxo:

```text
                 ┌─────────────────────┐
                 │     Kali Linux      │
                 └──────────┬──────────┘
                            │
                            ▼
                 ┌─────────────────────┐
                 │        SET          │
                 │ Social Engineering  │
                 │       Toolkit       │
                 └──────────┬──────────┘
                            │
                            ▼
                 ┌─────────────────────┐
                 │ Website Attack      │
                 │      Vectors        │
                 └──────────┬──────────┘
                            │
                            ▼
                 ┌─────────────────────┐
                 │ Credential Harvester│
                 └──────────┬──────────┘
                            │
                            ▼
                 ┌─────────────────────┐
                 │ Ambiente controlado │
                 │     de laboratório  │
                 └──────────┬──────────┘
                            │
                            ▼
                 ┌─────────────────────┐
                 │ Análise dos riscos  │
                 └──────────┬──────────┘
                            │
                            ▼
                 ┌─────────────────────┐
                 │ Controles defensivos│
                 └─────────────────────┘
```

---

# 🎓 1.8 Conclusão

O projeto permitiu analisar, de forma prática, conceitos relacionados à **Engenharia Social e Phishing**, utilizando o Kali Linux e o Social-Engineer Toolkit em um ambiente controlado.

O principal aprendizado não está apenas na utilização da ferramenta, mas na compreensão de como um ataque pode explorar o **fator humano**.

A partir dessa análise, torna-se possível compreender a importância de:

> **Pessoas + Processos + Tecnologia**

como elementos fundamentais de uma estratégia de Segurança da Informação.

A realização de testes controlados permite que profissionais de Cybersecurity compreendam os métodos utilizados por atacantes e, principalmente, desenvolvam **controles preventivos, mecanismos de detecção e estratégias de conscientização**.

---

# 🛡️ Considerações Éticas

Este projeto possui finalidade exclusivamente:

* 🎓 acadêmica;
* 🧪 experimental;
* 🔐 defensiva;
* 🧠 educacional.

Não devem ser utilizados:

* sistemas de terceiros;
* contas reais;
* credenciais reais;
* serviços bancários;
* redes corporativas sem autorização;
* páginas de terceiros sem autorização;
* informações pessoais;
* infraestrutura de produção.

Todos os testes devem ocorrer em um **laboratório isolado e autorizado**.

---

## 👨‍💻 Autor

**Lucas da Costa**

**Analista de Sistemas | Foco em Cybersecurity | Segurança da Informação**

Projeto desenvolvido como parte da formação:

🎓 **CyberSecurity Specialist**

---

## 📚 Principais conceitos estudados

`Cybersecurity` `Information Security` `Social Engineering` `Phishing` `Spear Phishing` `Kali Linux` `SET` `Web Security` `Credential Harvesting` `Security Awareness` `Ethical Hacking` `Cyber Defense`

---

> 🔐 **Conhecimento em Cybersecurity deve ser utilizado para compreender, proteger e fortalecer ambientes digitais — nunca para comprometer sistemas sem autorização.**
