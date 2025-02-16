### 🕵️‍♂️ Inteligência de Código Aberto (OSINT) 

A Inteligência de Código Aberto (**OSINT**) é a arte de coletar e analisar informações públicas para gerar conhecimento útil. No mundo da **segurança cibernética**, essa prática ajuda a identificar ameaças, vulnerabilidades e exposições de dados antes que sejam exploradas por agentes mal-intencionados.

---

### 🔍 Informações vs. Inteligência
Os termos **informações** e **inteligência** podem parecer sinônimos, mas possuem diferenças fundamentais:
- **📊 Informações**: Dados brutos sobre um determinado tema, extraídos de fontes públicas.
- **🧠 Inteligência**: Análise aprofundada dessas informações para gerar insights estratégicos.

📌 **Exemplo prático:** Uma empresa pode monitorar fóruns de hackers para encontrar discussões sobre vulnerabilidades emergentes. Se detectar uma ameaça em potencial, pode tomar medidas preventivas para proteger sua rede.

---

### 🛡️ Como a OSINT Ajuda na Segurança Cibernética
A OSINT é amplamente utilizada para:
✔️ **Detectar exposições de dados** (credenciais vazadas, IPs vulneráveis).
✔️ **Analisar ameaças cibernéticas** (hackers discutindo falhas de segurança).
✔️ **Avaliar defesas de sistemas** (testando firewalls e permissões inadequadas).
✔️ **Identificar vulnerabilidades desconhecidas** antes que sejam exploradas.

---

### 🔧 Ferramentas OSINT e Exemplos de Uso
Aqui estão algumas das ferramentas OSINT mais eficazes, organizadas por categoria:

#### 🏴‍☠️ **Coleta de Informações Gerais**
- **OSINT Framework** - Diretório de ferramentas para buscas diversas.
- **Maltego** - Permite visualizar conexões e redes complexas.
- **SpiderFoot** - Automação da coleta de dados em fontes abertas.

📜 **Exemplo de uso (SpiderFoot CLI)**:
```bash
spiderfoot -m "sfp_whois, sfp_dns" -q example.com
```

#### 🔥 **Análise de Ameaças e Segurança**
- **MITRE ATT&CK** - Banco de conhecimento sobre táticas de ataque.
- **Shodan** - Motor de busca para dispositivos expostos na internet.
- **Censys** - Alternativa ao Shodan para busca de sistemas vulneráveis.

📜 **Exemplo de consulta no Shodan**:
```bash
shodan search "apache" port:80
```

#### 🔐 **Verificação de Credenciais Vazadas**
- **Have I Been Pwned** - Pesquisa contas comprometidas.
- **DeHashed** - Busca credenciais e informações vazadas.
- **LeakCheck** - Identifica senhas e e-mails comprometidos.

📜 **Exemplo de uso (Have I Been Pwned API)**:
```bash
curl -s "https://haveibeenpwned.com/api/v2/breachedaccount/test@example.com"
```

#### 🕵️‍♂️ **Análise de Domínios e Redes**
- **VirusTotal** - Escaneia URLs e arquivos suspeitos.
- **Whois Lookup** - Obtém informações sobre domínios registrados.
- **TheHarvester** - Coleta e-mails, subdomínios e hosts relacionados.

📜 **Exemplo de uso (TheHarvester)**:
```bash
theharvester -d example.com -l 500 -b google
```

---

### 🎯 Conclusão
A **OSINT** é um componente essencial da segurança cibernética. Profissionais que dominam essas ferramentas têm uma vantagem competitiva ao identificar ameaças antes que elas se tornem um problema real.

👨‍💻 **Dica Final:** Pratique com essas ferramentas em ambientes controlados e respeite sempre a ética e a legalidade da coleta de dados. 🚀

