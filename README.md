<div align="center">
  <img src="https://capsule-render.vercel.app/api?type=waving&color=0:3B0764,50:7C3AED,100:DB2777&height=220&section=header&text=JANDERIK&fontSize=82&fontColor=ffffff&animation=twinkling&fontAlignY=36&desc=Purple%20Team%20%E2%80%A2%20Detection%20Engineering%20%E2%80%A2%20AI%20Security&descSize=18&descAlignY=58" width="100%" alt="Jandérik Marins"/>
</div>

<p align="center">
  <a href="https://github.com/janderik"><img src="https://readme-typing-svg.demolab.com?font=Fira+Code&weight=500&size=18&duration=3200&pause=900&color=A78BFA&center=true&vCenter=true&width=640&height=45&lines=O+Red+ataca.+O+Blue+detecta.+Eu+fecho+o+ciclo.;Adversary+Emulation+%E2%86%92+Detection+Engineering;Se+n%C3%A3o+foi+testada%2C+a+detec%C3%A7%C3%A3o+%C3%A9+s%C3%B3+esperan%C3%A7a.;IA+aplicada+ao+ataque+e+%C3%A0+defesa" alt="Typing SVG"/></a>
</p>

<p align="center">
  <img src="https://img.shields.io/badge/Purple%20Team-7C3AED?style=for-the-badge" alt="Purple Team"/>
  <img src="https://img.shields.io/badge/Harvard-Certified-A51C30?style=for-the-badge" alt="Harvard Certified"/>
  <img src="https://img.shields.io/badge/EC--Council-CEH-0B3D91?style=for-the-badge" alt="CEH"/>
  <img src="https://img.shields.io/badge/EC--Council-CHFI-0B3D91?style=for-the-badge" alt="CHFI"/>
  <img src="https://img.shields.io/badge/P%C3%B3s-Cybersecurity-1F2937?style=for-the-badge" alt="Pós-graduação em Cybersecurity"/>
  <a href="https://www.linkedin.com/in/j4nderik/"><img src="https://img.shields.io/badge/LinkedIn-0A66C2?style=for-the-badge&logo=linkedin&logoColor=white" alt="LinkedIn"/></a>
</p>

---

```yaml
whoami:
  nome:       Jandérik Marins
  papel:      Purple Team · Detection Engineering · Engenharia de IA
  hoje:       Cibersegurança e inteligência de dados em autarquia federal da saúde
  método:     emular → observar → detectar → validar → endurecer → repetir
  linguagem:  MITRE ATT&CK · Sigma · YARA · DFIR · Threat Intel
  certs:      Harvard · CEH · CHFI · OSCP (em andamento)
  base:       Palmas, TO — Brasil 🇧🇷
```

Trabalho no ponto onde ataque e defesa se encontram. Emulo o adversário com as mesmas técnicas que ele usa, meço o que o SOC enxerga e, onde não enxerga, escrevo a detecção que faltava e provo que ela dispara. Ataque sem detecção vira só relatório; detecção sem ataque vira só suposição. Meu trabalho é juntar os dois.

Também construo o ferramental: SIEM, forense, threat intel e detecção com machine learning, tudo open source e pensado para a realidade brasileira (LGPD, CPF/CNPJ, setor público).

---

### 🟣 O ciclo

```mermaid
flowchart LR
    A["🔴 Emular<br/>vuln-forge"] --> B["📡 Coletar<br/>SentinelEye"]
    B --> C["🔵 Detectar<br/>Sigma · YARA · LogSentinel"]
    C --> D["🧪 Validar<br/>sigma-tester · yara-tester"]
    D --> E["🛡️ Responder<br/>Forensis"]
    E --> F["📚 Aprender<br/>ThreatPulse"]
    F --> A

    classDef red fill:#450A0A,stroke:#EF4444,color:#FECACA
    classDef blue fill:#0C1E3D,stroke:#3B82F6,color:#BFDBFE
    classDef purple fill:#2E1065,stroke:#A78BFA,color:#EDE9FE
    class A red
    class B,C,E blue
    class D,F purple
```

Cada ferramenta abaixo cobre uma etapa desse ciclo. Juntas, elas formam um laboratório completo de Purple Team.

---

### ⚔️ Arsenal

<table>
  <tr>
    <td width="50%" valign="top">
      <h4>🛰️ <a href="https://github.com/janderik/sentinel-eye">SentinelEye</a></h4>
      <sub>🔵 TELEMETRIA E CORRELAÇÃO</sub><br/>
      SIEM + HIDS: ingestão de Syslog e eventos Windows, regras Sigma nativas, motor de correlação e API REST.<br/><br/>
      <img src="https://img.shields.io/badge/Python-3776AB?style=flat-square&logo=python&logoColor=white"/> <img src="https://img.shields.io/badge/SIEM-1F2937?style=flat-square"/> <img src="https://img.shields.io/badge/Sigma-1F2937?style=flat-square"/>
    </td>
    <td width="50%" valign="top">
      <h4>🔍 <a href="https://github.com/janderik/forensis">Forensis</a></h4>
      <sub>🔵 RESPOSTA E FORENSE</sub><br/>
      Toolkit de DFIR: análise de memória, imagem de disco, file carving, super-timeline e relatório pronto para o caso.<br/><br/>
      <img src="https://img.shields.io/badge/Python-3776AB?style=flat-square&logo=python&logoColor=white"/> <img src="https://img.shields.io/badge/DFIR-1F2937?style=flat-square"/> <img src="https://img.shields.io/badge/CLI-1F2937?style=flat-square"/>
    </td>
  </tr>
  <tr>
    <td width="50%" valign="top">
      <h4>📡 <a href="https://github.com/janderik/threat-pulse">ThreatPulse</a></h4>
      <sub>🟣 INTELIGÊNCIA QUE ALIMENTA A EMULAÇÃO</sub><br/>
      Coleta IOCs em fontes OSINT, correlaciona, mapeia para o MITRE ATT&amp;CK e expõe tudo via API.<br/><br/>
      <img src="https://img.shields.io/badge/Python-3776AB?style=flat-square&logo=python&logoColor=white"/> <img src="https://img.shields.io/badge/Threat%20Intel-1F2937?style=flat-square"/> <img src="https://img.shields.io/badge/ATT%26CK-1F2937?style=flat-square"/>
    </td>
    <td width="50%" valign="top">
      <h4>🧠 <a href="https://github.com/janderik/log-sentinel">LogSentinel</a></h4>
      <sub>🔵 DETECÇÃO COM MACHINE LEARNING</sub><br/>
      Pega o que a regra estática não vê: detecção de anomalias com Isolation Forest, classificação e busca de padrões em logs.<br/><br/>
      <img src="https://img.shields.io/badge/Python-3776AB?style=flat-square&logo=python&logoColor=white"/> <img src="https://img.shields.io/badge/scikit--learn-F7931E?style=flat-square&logo=scikitlearn&logoColor=white"/> <img src="https://img.shields.io/badge/FastAPI-009688?style=flat-square&logo=fastapi&logoColor=white"/>
    </td>
  </tr>
  <tr>
    <td width="50%" valign="top">
      <h4>🇧🇷 <a href="https://github.com/janderik/data-guardian">DataGuardian</a></h4>
      <sub>🟣 PRIVACIDADE E LGPD</sub><br/>
      Varre bancos e arquivos atrás de dados sensíveis (CPF, CNPJ, RG, cartões, credenciais) antes que o atacante faça isso.<br/><br/>
      <img src="https://img.shields.io/badge/Python-3776AB?style=flat-square&logo=python&logoColor=white"/> <img src="https://img.shields.io/badge/LGPD-009639?style=flat-square"/> <img src="https://img.shields.io/badge/Data%20Security-1F2937?style=flat-square"/>
    </td>
    <td width="50%" valign="top">
      <h4>🔐 <a href="https://github.com/janderik/crypta-pipe">CryptaPipe</a></h4>
      <sub>🟣 DADOS À PROVA DE ADULTERAÇÃO</sub><br/>
      Pipeline com criptografia ponta a ponta (AES-256-GCM, Ed25519), trilha de auditoria imutável e linhagem de dados.<br/><br/>
      <img src="https://img.shields.io/badge/Python-3776AB?style=flat-square&logo=python&logoColor=white"/> <img src="https://img.shields.io/badge/Crypto-1F2937?style=flat-square"/> <img src="https://img.shields.io/badge/Redis-DC382D?style=flat-square&logo=redis&logoColor=white"/>
    </td>
  </tr>
</table>

#### 🧰 Detection engineering

| Ferramenta | Lado | O que resolve |
|---|:---:|---|
| [**vuln-forge**](https://github.com/janderik/vuln-forge) | 🔴 | Reconhecimento de portas, serviços e falhas web, com correlação de CVEs |
| [**ioc-extractor**](https://github.com/janderik/ioc-extractor) | 🔵 | Extrai IOCs (IPs, domínios, URLs, hashes, CVEs, tokens) de qualquer texto, inclusive *defanged* |
| [**sigma-tester**](https://github.com/janderik/sigma-tester) | 🟣 | Testa regras Sigma antes de irem para produção: regra sem teste não sobe |
| [**yara-tester**](https://github.com/janderik/yara-tester) | 🟣 | Valida sintaxe, qualidade e desempenho de regras YARA |

---

### 🧭 Princípios

> **Detecção que nunca foi testada é só esperança.** Toda regra precisa de um ataque que a faça disparar.
>
> **Cobertura se mede em técnicas do ATT&CK, não em quantidade de regras.**
>
> **Pense como o atacante, entregue como engenheiro.** Ferramenta boa é a que o time consegue manter.

---

### 🛠️ Stack

<table>
  <tr>
    <td valign="top" width="33%">
      <b>🔴 Ofensivo</b><br/><br/>
      <img src="https://img.shields.io/badge/Kali_Linux-557C94?style=flat-square&logo=kalilinux&logoColor=white"/>
      <img src="https://img.shields.io/badge/Metasploit-2C2C2C?style=flat-square&logo=metasploit&logoColor=white"/>
      <img src="https://img.shields.io/badge/Burp_Suite-FF6633?style=flat-square&logo=burpsuite&logoColor=white"/>
      <img src="https://img.shields.io/badge/Nmap-0047AB?style=flat-square&logo=nmap&logoColor=white"/>
    </td>
    <td valign="top" width="33%">
      <b>🔵 Defensivo</b><br/><br/>
      <img src="https://img.shields.io/badge/MITRE_ATT%26CK-C0392B?style=flat-square"/>
      <img src="https://img.shields.io/badge/Sigma-1F2937?style=flat-square"/>
      <img src="https://img.shields.io/badge/YARA-1F2937?style=flat-square"/>
      <img src="https://img.shields.io/badge/Wireshark-1679A7?style=flat-square&logo=wireshark&logoColor=white"/>
    </td>
    <td valign="top" width="33%">
      <b>🟣 Engenharia e IA</b><br/><br/>
      <img src="https://img.shields.io/badge/Python-3776AB?style=flat-square&logo=python&logoColor=white"/>
      <img src="https://img.shields.io/badge/TypeScript-3178C6?style=flat-square&logo=typescript&logoColor=white"/>
      <img src="https://img.shields.io/badge/React-20232A?style=flat-square&logo=react&logoColor=61DAFB"/>
      <img src="https://img.shields.io/badge/Node.js-339933?style=flat-square&logo=nodedotjs&logoColor=white"/>
      <img src="https://img.shields.io/badge/PostgreSQL-316192?style=flat-square&logo=postgresql&logoColor=white"/>
      <img src="https://img.shields.io/badge/Docker-2496ED?style=flat-square&logo=docker&logoColor=white"/>
      <img src="https://img.shields.io/badge/Linux-FCC624?style=flat-square&logo=linux&logoColor=black"/>
      <img src="https://img.shields.io/badge/scikit--learn-F7931E?style=flat-square&logo=scikitlearn&logoColor=white"/>
    </td>
  </tr>
</table>

---

### 📊 Atividade

<p align="center">
  <img height="165" src="https://github-stats-extended.vercel.app/api?username=janderik&show_icons=true&theme=radical&include_all_commits=true&count_private=true&hide_border=true&bg_color=0d1117&title_color=A78BFA&icon_color=DB2777" alt="GitHub stats"/>
  <img height="165" src="https://github-stats-extended.vercel.app/api/top-langs/?username=janderik&layout=compact&langs_count=6&theme=radical&hide_border=true&bg_color=0d1117&title_color=A78BFA" alt="Top languages"/>
</p>

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/janderik/janderik/output/pacman-contribution-graph-dark.svg">
  <source media="(prefers-color-scheme: light)" srcset="https://raw.githubusercontent.com/janderik/janderik/output/pacman-contribution-graph.svg">
  <img alt="Gráfico de contribuições em Pac-Man" src="https://raw.githubusercontent.com/janderik/janderik/output/pacman-contribution-graph.svg" width="100%">
</picture>

---

<details>
<summary>🇺🇸 <b>English</b></summary>
<br/>

**Purple Team operator from Brazil.** I work where offense meets defense: I emulate real adversary TTPs, measure what the SOC actually sees, and when it doesn't, I write the missing detection and prove it fires. Harvard-certified, CEH, CHFI, OSCP in progress, postgraduate in Cybersecurity, and an AI engineer. Currently responsible for cybersecurity and data intelligence at a federal healthcare regulatory body.

I also build the tooling: SIEM, DFIR, threat intel and ML-based detection, all open source and built with Brazilian context in mind (LGPD, CPF/CNPJ). Stars, issues and PRs are welcome.

</details>

<p align="center">
  <sub>Achou um bug ou tem uma ideia? Abra uma issue em qualquer projeto. Contribuições são bem-vindas.</sub>
</p>

<div align="center">
  <img src="https://capsule-render.vercel.app/api?type=waving&color=0:DB2777,50:7C3AED,100:3B0764&height=110&section=footer" width="100%"/>
</div>
