# Use as Ferramentas SIEM para proteger as organizações
Anteriormente, você foi apresentado às ferramentas de gerenciamento de eventos e informações de segurança (SIEM) e a alguns Painéis SIEM. Você também aprendeu sobre diferentes ameaças, Riscos e vulnerabilidades que uma organização pode enfrentar. Nesta leitura, você aprenderá mais sobre os dados do Painel SIEM e como os profissionais de segurança cibernética usam esses dados para identificar uma possível ameaça, risco ou vulnerabilidade.

## Splunk
A Splunk oferece diferentes opções de ferramentas de SIEM: Splunk® Enterprise e Splunk® Nuvem. Ambas permitem que você analise os dados de uma organização em Painéis. Isso ajuda os profissionais de segurança a gerenciar a infraestrutura interna de uma organização, coletando, pesquisando, monitorando e analisando dados de registros de várias fontes para obter visibilidade total das operações diárias de uma organização.

## Analise os seguintes painéis do Splunk e suas finalidades:

### Painel de postura de segurança
O painel de postura de segurança foi projetado para Centros de operações de segurança (SOC). Ele exibe as últimas 24 horas dos eventos e tendências notáveis relacionados à segurança de uma organização e permite que os profissionais de segurança determinem se a infraestrutura e as políticas de segurança estão funcionando conforme projetado. Os analistas de segurança podem usar esse painel para monitorar e investigar possíveis ameaças em tempo real, como atividades de rede suspeitas originadas de um endereço IP específico. 

### Painel de resumo executivo
O painel de resumo executivo analisa e monitora a saúde geral da organização ao longo do tempo. Isso ajuda as Equipes de segurança a melhorar as medidas de segurança que reduzem o Risco. Os analistas de segurança podem usar esse painel para fornecer insights de alto nível às partes interessadas, como a geração de um resumo dos incidentes de segurança e das tendências em um período específico.

### Painel de revisão de incidentes
O Painel de revisão de incidentes permite que os analistas identifiquem padrões suspeitos que podem ocorrer no caso de um incidente. Ele ajuda a destacar os itens de maior Risco que precisam de revisão imediata por um analista. Esse Painel pode ser muito útil porque fornece uma linha do tempo visual dos eventos que levaram a um incidente.

### Painel de análise de risco
O Painel de análise de risco ajuda os analistas a identificar o risco para cada objeto de risco (por exemplo, um usuário específico, um computador ou um endereço IP). Ele mostra mudanças em atividades ou comportamentos relacionados a riscos, como a geração de registros de um usuário fora do horário normal de trabalho ou o tráfego de rede anormalmente alto de um computador específico. Um analista de segurança pode usar esse Painel para analisar o impacto potencial das vulnerabilidades em recursos críticos, o que ajuda os analistas a priorizarem seus esforços de redução de riscos.

### Crônica
O Chronicle é uma ferramenta SIEM nativa da nuvem do Google que retém, analisa e pesquisa dados de registro para identificar possíveis ameaças à segurança, riscos e vulnerabilidades. O Chronicle permite coletar e analisar dados de registros de acordo com:

Um recurso específico

Um nome de domínio

Um usuário

Um endereço IP

O Chronicle fornece vários painéis que ajudam os analistas a monitorar os registros de uma organização, criar filtros e alertas e acompanhar nomes de domínio suspeitos.

### Analise os seguintes painéis do Chronicle e suas finalidades:

Painel de insights da empresa
O Painel de insights da empresa destaca os alertas recentes. Ele identifica nomes de domínios suspeitos nos registros, conhecidos como indicadores de comprometimento (IOCs). Cada resultado é rotulado com uma pontuação de confiança para indicar a probabilidade de uma ameaça. Ele também fornece um nível de gravidade que indica a importância de cada ameaça para a organização. Um analista de segurança pode usar esse painel para monitorar tentativas de login ou de acesso a dados relacionados a um recurso crítico - como um aplicativo ou sistema - de locais ou dispositivos incomuns.

Painel deingestão e integridade de dados 
O painel de ingestão e integridade de dados mostra o número de registros de eventos, as gerações de registros e as taxas de sucesso dos dados que estão sendo processados no Chronicle. Um analista de segurança pode usar esse painel para garantir que as origens de registros estejam configuradas corretamente e que os registros sejam recebidos sem erros. Isso ajuda a garantir que os problemas relacionados aos registros sejam resolvidos para que a equipe de segurança tenha acesso aos dados de registro de que precisa.

Painel de correspondências deIOC 
O painel de correspondências de IOC indica as principais ameaças, riscos e vulnerabilidades da organização. Os profissionais de segurança usam esse painel para observar nomes de domínio, endereços IP e IoCs de dispositivos ao longo do tempo a fim de identificar tendências. Essas informações são então usadas para direcionar o foco da equipe de segurança para as ameaças de maior prioridade. Por exemplo, os analistas de segurança podem usar esse painel para procurar atividades adicionais associadas a um alerta, como um login de usuário suspeito em uma localização geográfica incomum. 

Painelprincipal 
O painel principal exibe um resumo de alto nível das informações relacionadas à ingestão de dados, aos alertas e à atividade de eventos da organização ao longo do tempo. Os profissionais de segurança podem usar esse painel para acessar uma linha do tempo de eventos de segurança - como um pico de tentativas de login com falha - para identificar tendências de ameaças em fontes de registros, dispositivos, endereços IP e locais físicos.

Painel dedetecções de regras 
O painel de detecções de regras fornece estatísticas relacionadas a incidentes com as maiores ocorrências, gravidades e detecções ao longo do tempo. Os analistas de segurança podem usar esse painel para acessar uma lista de todos os alertas acionados por uma regra de detecção específica, como uma regra criada para alertar sempre que um usuário abrir um anexo malicioso conhecido de um e-mail. Em seguida, os analistas usam essas estatísticas para ajudar a gerenciar incidentes recorrentes e estabelecer táticas de redução de riscos para reduzir o nível de risco de uma organização.

Painel devisão geral do login do usuário 
O painel de visão geral do login do usuário fornece informações sobre o comportamento de acesso do usuário em toda a organização. Os analistas de segurança podem usar esse painel para acessar uma lista de todos os eventos de login do usuário para identificar atividades incomuns do usuário, como um usuário que faz login em vários locais ao mesmo tempo. Essas informações são usadas para ajudar a reduzir as ameaças, os riscos e as vulnerabilidades das contas de usuários e dos aplicativos da organização.

Principais conclusões
As Ferramentas SIEM fornecem Painéis que ajudam os profissionais de segurança a organizar e concentrar seus esforços de segurança. Isso é importante porque permite que os analistas reduzam os riscos identificando, analisando e corrigindo os itens de maior prioridade em tempo hábil. Mais adiante no programa, você terá a oportunidade de praticar o uso de vários recursos e comandos da ferramenta SIEM para consultas de pesquisa.

Suricata
O Suricata é um software de código aberto de análise de rede e detecção de ameaças. O software de análise de rede e detecção de ameaças é usado para inspecionar o Tráfego de rede para identificar comportamentos suspeitos e gerar geração de registros de dados de rede. O software de detecção encontra atividades entre usuários, computadores ou endereços IP (Protocolo de Internet) para ajudar a descobrir possíveis ameaças, riscos ou vulnerabilidades.

O Suricata foi desenvolvido pela OISF (Open Informações Security Foundation). A OISF se dedica a manter o uso do código aberto do projeto Suricata para garantir que ele seja gratuito e esteja disponível ao público. O Suricata é amplamente utilizado nos setores público e privado e se integra a muitas ferramentas SIEM e a outras ferramentas de segurança. A Suricata também será discutida em mais detalhes posteriormente no programa.

Principais conclusões
As ferramentas de código aberto são amplamente utilizadas na profissão de segurança cibernética. Ao longo do programa de certificação, você terá várias oportunidades de aprender e explorar ferramentas de código aberto e proprietárias com mais profundidade.