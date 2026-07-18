# Glossário Técnico — Mundo VoIP e Telecomunicações

Lista de termos e siglas técnicas usadas no universo VoIP, SIP Trunk, SMS e telefonia móvel.

---

## 1. Sinalização e Protocolos VoIP

| Sigla / Termo | Significado | Descrição |
|---|---|---|
| **SIP** | Session Initiation Protocol | Protocolo de sinalização usado para iniciar, modificar e encerrar sessões de voz, vídeo e mensagens sobre IP (RFC 3261). |
| **SIP Trunk** | Tronco SIP | Conexão virtual entre um PBX IP e uma operadora/provedor VoIP, substituindo links físicos E1/T1. Permite múltiplas chamadas simultâneas (canais). |
| **SDP** | Session Description Protocol | Protocolo que descreve os parâmetros de mídia de uma sessão (codecs, portas, endereços IP). Viaja dentro das mensagens SIP. |
| **RTP** | Real-time Transport Protocol | Protocolo que transporta a mídia (áudio/vídeo) em tempo real. |
| **RTCP** | RTP Control Protocol | Protocolo de controle do RTP; carrega estatísticas de qualidade (jitter, perda de pacotes, latência). |
| **SRTP** | Secure RTP | Versão criptografada do RTP para proteger a mídia da chamada. |
| **TLS** | Transport Layer Security | Criptografia da sinalização SIP (SIP sobre TLS, porta 5061). |
| **IAX / IAX2** | Inter-Asterisk eXchange | Protocolo nativo do Asterisk para interligação entre servidores; sinalização e mídia no mesmo fluxo (porta 4569/UDP). |
| **H.323** | — | Conjunto de protocolos ITU-T para comunicação multimídia sobre IP, antecessor do SIP. |
| **MGCP** | Media Gateway Control Protocol | Protocolo de controle de gateways de mídia. |
| **SCCP / Skinny** | Skinny Client Control Protocol | Protocolo proprietário da Cisco para telefones IP. |
| **WebRTC** | Web Real-Time Communication | Tecnologia para comunicação de voz/vídeo diretamente no navegador, sem plugins. |
| **SIP URI** | SIP Uniform Resource Identifier | Endereço SIP no formato `sip:usuario@dominio.com`. |
| **REGISTER** | — | Método SIP usado por um dispositivo para registrar sua localização em um registrar/servidor SIP. |
| **INVITE** | — | Método SIP que inicia uma chamada. |
| **OPTIONS** | — | Método SIP usado para verificar disponibilidade e capacidades (usado como *keep-alive* / qualify). |
| **DTMF** | Dual-Tone Multi-Frequency | Tons de discagem (teclas). Em VoIP pode ser transmitido inband, via RFC 2833/4733 ou SIP INFO. |
| **RFC 2833 / RFC 4733** | — | Padrão para transporte de DTMF como eventos dentro do RTP. |
| **ENUM** | E.164 Number Mapping | Mapeamento de números telefônicos E.164 para URIs SIP via DNS. |

## 2. Infraestrutura e Equipamentos

| Sigla / Termo | Significado | Descrição |
|---|---|---|
| **PBX** | Private Branch Exchange | Central telefônica privada. Um IP-PBX (como o Asterisk) opera sobre redes IP. |
| **IP-PBX** | — | PBX baseado em IP (ex.: Asterisk, FreePBX, Issabel). |
| **SBC** | Session Border Controller | Elemento de borda que protege, normaliza e controla o tráfego SIP entre redes (segurança, NAT, transcodificação, topologia oculta). |
| **ATA** | Analog Telephone Adapter | Adaptador que converte telefones analógicos para VoIP (portas FXS). |
| **Gateway VoIP** | — | Equipamento que interliga redes IP com redes TDM (E1, FXO/FXS). |
| **FXS** | Foreign eXchange Subscriber | Porta que entrega tom de linha ao telefone analógico (lado da central). |
| **FXO** | Foreign eXchange Office | Porta que se conecta a uma linha telefônica analógica da operadora (lado do assinante). |
| **E1** | — | Link digital TDM europeu/brasileiro com 30 canais de voz (2,048 Mbps). |
| **T1** | — | Link digital TDM norte-americano com 24 canais (1,544 Mbps). |
| **PRI** | Primary Rate Interface | Interface ISDN de acesso primário (E1 = 30B+D, T1 = 23B+D). |
| **BRI** | Basic Rate Interface | Interface ISDN de acesso básico (2B+D). |
| **ISDN / RDSI** | Integrated Services Digital Network | Rede digital de serviços integrados (telefonia digital TDM). |
| **TDM** | Time Division Multiplexing | Multiplexação por divisão de tempo, base da telefonia digital tradicional. |
| **PSTN / RTPC** | Public Switched Telephone Network | Rede pública de telefonia comutada (rede telefônica tradicional). |
| **POTS** | Plain Old Telephone Service | Serviço telefônico analógico convencional. |
| **DAHDI** | Digium/Asterisk Hardware Device Interface | Camada de drivers do Asterisk para placas de telefonia TDM. |
| **Softphone** | — | Aplicativo de telefone SIP para computador ou celular (ex.: Zoiper, Linphone, MicroSIP). |
| **Endpoint** | — | Qualquer dispositivo terminal SIP (telefone IP, softphone, ATA, tronco). |
| **Registrar** | — | Servidor SIP que aceita registros (REGISTER) e mantém a localização dos usuários. |
| **Proxy SIP** | — | Servidor que roteia mensagens SIP entre endpoints (ex.: Kamailio, OpenSIPS). |
| **B2BUA** | Back-to-Back User Agent | Elemento que atua como UA em ambos os lados da chamada, controlando toda a sessão (ex.: Asterisk, SBCs). |
| **UA / UAC / UAS** | User Agent (Client/Server) | Entidade SIP que origina (UAC) ou responde (UAS) requisições. |

## 3. Numeração e Roteamento

| Sigla / Termo | Significado | Descrição |
|---|---|---|
| **DID / DDR** | Direct Inward Dialing / Discagem Direta a Ramal | Número telefônico público que encaminha chamadas diretamente a um ramal ou sistema. |
| **DDD** | Discagem Direta à Distância | Código de área nacional no Brasil (ex.: 11, 21). |
| **DDI** | Discagem Direta Internacional | Chamadas internacionais (código do país, ex.: +55). |
| **E.164** | — | Padrão ITU-T de numeração telefônica internacional (ex.: +5511999999999, máx. 15 dígitos). |
| **CSP** | Código de Seleção de Prestadora | Código de operadora de longa distância no Brasil (ex.: 15, 21, 31). |
| **CNL** | Código Nacional de Localidade | Base de localidades da Anatel usada em tarifação e roteamento. |
| **LCR** | Least Cost Routing | Roteamento de menor custo — escolhe a rota/operadora mais barata para cada chamada. |
| **Portabilidade Numérica** | — | Possibilidade de manter o número ao trocar de operadora (no Brasil, gerida pela ABR Telecom). |
| **CLI / CLID** | Calling Line Identification | Identificação do número chamador (BINA). |
| **CNAM** | Caller ID Name | Nome associado ao identificador de chamadas. |
| **ANI** | Automatic Number Identification | Identificação automática do número de origem (rede/tarifação). |
| **DNIS** | Dialed Number Identification Service | Número que foi discado (destino), útil em troncos com múltiplos DIDs. |
| **NPA / NXX** | Numbering Plan Area | Estrutura do plano de numeração norte-americano. |
| **Spoofing de CLI** | — | Falsificação do número de origem — prática combatida por mecanismos como STIR/SHAKEN. |
| **STIR/SHAKEN** | Secure Telephony Identity Revisited / Signature-based Handling of Asserted information using toKENs | Framework de autenticação de identidade de chamadas para combater robocalls e spoofing. |

## 4. Telefonia Móvel (MNO, MVNO e afins)

| Sigla / Termo | Significado | Descrição |
|---|---|---|
| **MNO** | Mobile Network Operator | Operadora móvel com rede própria (espectro, ERBs, core). Ex.: Vivo, Claro, TIM. |
| **MVNO** | Mobile Virtual Network Operator | Operadora móvel virtual — presta serviço usando a rede de uma MNO. Pode ser *full*, *light* ou credenciada (modelo Anatel). |
| **MVNE** | Mobile Virtual Network Enabler | Empresa que fornece infraestrutura/plataformas para MVNOs operarem. |
| **MVNA** | Mobile Virtual Network Aggregator | Agregador que intermedia acordos entre MNOs e várias MVNOs. |
| **MCC** | Mobile Country Code | Código do país na rede móvel (Brasil = 724). Definido na ITU E.212. |
| **MNC** | Mobile Network Code | Código da operadora dentro do país (junto com MCC forma o PLMN ID). Ex.: 724-06 (Vivo). |
| **PLMN** | Public Land Mobile Network | Rede móvel terrestre pública, identificada por MCC+MNC. |
| **IMSI** | International Mobile Subscriber Identity | Identidade única do assinante no SIM (MCC + MNC + MSIN). |
| **MSIN** | Mobile Subscriber Identification Number | Parte do IMSI que identifica o assinante dentro da operadora. |
| **IMEI** | International Mobile Equipment Identity | Identidade única do aparelho (hardware). |
| **ICCID** | Integrated Circuit Card Identifier | Número de série do chip SIM. |
| **SIM / eSIM** | Subscriber Identity Module | Cartão (ou chip embarcado, no caso do eSIM) que armazena a identidade do assinante. |
| **MSISDN** | Mobile Station International Subscriber Directory Number | O número de telefone do assinante móvel no formato internacional. |
| **HLR** | Home Location Register | Base de dados central da operadora com os assinantes (redes 2G/3G). |
| **HSS** | Home Subscriber Server | Evolução do HLR nas redes IMS/LTE. |
| **VLR** | Visitor Location Register | Registro temporário de assinantes visitantes em uma área. |
| **MSC** | Mobile Switching Center | Central de comutação da rede móvel. |
| **ERB / BTS** | Estação Rádio Base / Base Transceiver Station | Antena/estação que conecta os celulares à rede. |
| **eNodeB / gNodeB** | — | Estações base das redes 4G (LTE) e 5G (NR), respectivamente. |
| **EPC** | Evolved Packet Core | Núcleo de rede do LTE. |
| **IMS** | IP Multimedia Subsystem | Arquitetura de rede para serviços multimídia sobre IP (base do VoLTE). |
| **VoLTE** | Voice over LTE | Voz sobre a rede 4G usando IMS. |
| **VoNR** | Voice over New Radio | Voz nativa sobre a rede 5G standalone. |
| **VoWiFi / WiFi Calling** | Voice over Wi-Fi | Chamadas de voz da operadora transportadas por Wi-Fi via IMS. |
| **CSFB** | Circuit Switched FallBack | Mecanismo em que o LTE devolve a chamada de voz para a rede 2G/3G. |
| **Roaming** | — | Uso da rede de outra operadora (nacional ou internacional). |
| **APN** | Access Point Name | Ponto de acesso que conecta o dispositivo móvel à rede de dados. |
| **SS7** | Signaling System No. 7 | Sistema de sinalização das redes telefônicas tradicionais e móveis (MAP, ISUP). |
| **ISUP** | ISDN User Part | Parte do SS7 responsável pela sinalização de chamadas. |
| **MAP** | Mobile Application Part | Protocolo SS7 usado em serviços móveis (roaming, SMS, localização). |
| **SIGTRAN** | Signaling Transport | Transporte de sinalização SS7 sobre IP. |
| **Diameter** | — | Protocolo AAA usado nas redes LTE/IMS (sucessor do RADIUS na telefonia móvel). |

## 5. SMS e Mensageria

| Sigla / Termo | Significado | Descrição |
|---|---|---|
| **SMS** | Short Message Service | Serviço de mensagens curtas (até 160 caracteres GSM-7 por segmento). |
| **MMS** | Multimedia Messaging Service | Serviço de mensagens multimídia (imagens, áudio, vídeo). |
| **SMSC** | Short Message Service Center | Central da operadora que armazena e encaminha os SMS. |
| **SMPP** | Short Message Peer-to-Peer | Protocolo padrão para envio de SMS em larga escala entre aplicações e SMSCs (portas 2775/3550). |
| **A2P** | Application-to-Person | SMS enviado de uma aplicação para uma pessoa (notificações, OTP, marketing). |
| **P2P** | Person-to-Person | SMS trocado entre duas pessoas. |
| **P2A** | Person-to-Application | Mensagem de uma pessoa para uma aplicação (ex.: votação por SMS). |
| **OTP** | One-Time Password | Senha de uso único, geralmente entregue por SMS. |
| **Short Code** | — | Número curto (ex.: 5 dígitos) usado para serviços A2P. |
| **Long Code / LC** | — | Número longo (formato comum) usado para envio de SMS. |
| **Sender ID** | — | Identificador alfanumérico do remetente do SMS (onde permitido). |
| **DLR** | Delivery Report | Confirmação de entrega do SMS ao destinatário. |
| **GSM-7 / UCS-2** | — | Codificações de caracteres em SMS. GSM-7 permite 160 caracteres; UCS-2 (acentos/emojis) reduz para 70. |
| **Concatenação (UDH)** | User Data Header | Mecanismo que divide mensagens longas em múltiplos segmentos reagrupados no destino. |
| **RCS** | Rich Communication Services | Evolução do SMS com recursos avançados (chat, mídia, verificação de remetente). |
| **USSD** | Unstructured Supplementary Service Data | Serviço interativo por códigos (ex.: `*222#`), sessão em tempo real, sem armazenamento. |
| **SMS Hub** | — | Intermediário que interliga operadoras/agregadores para tráfego internacional de SMS. |
| **Agregador (Aggregator)** | — | Empresa que centraliza envio de SMS A2P conectando empresas às operadooras. |
| **Grey Route** | — | Rota não autorizada/irregular de terminação de SMS ou voz, sem acordo comercial. |
| **SIM Farm** | — | Uso (geralmente irregular) de múltiplos chips para terminar tráfego A2P como se fosse P2P. |

## 6. Codecs e Mídia

| Sigla / Termo | Significado | Descrição |
|---|---|---|
| **Codec** | Coder-Decoder | Algoritmo de codificação/decodificação de áudio ou vídeo. |
| **G.711** | — | Codec de voz sem compressão (64 kbps). Variantes: **A-law** (alaw, Brasil/Europa) e **µ-law** (ulaw, EUA/Japão). |
| **G.729** | — | Codec comprimido (8 kbps), economiza banda com boa qualidade. |
| **G.722** | — | Codec HD (wideband, 16 kHz) — "voz em alta definição". |
| **Opus** | — | Codec moderno, flexível (narrowband a fullband), padrão do WebRTC. |
| **GSM (codec)** | — | Codec de 13 kbps originário da telefonia celular. |
| **iLBC** | Internet Low Bitrate Codec | Codec robusto a perda de pacotes. |
| **AMR / AMR-WB** | Adaptive Multi-Rate | Codecs usados em redes móveis (AMR-WB = HD Voice no celular). |
| **EVS** | Enhanced Voice Services | Codec de voz de última geração para VoLTE/5G. |
| **Transcodificação** | — | Conversão de um codec para outro (consome CPU; evitá-la reduz latência e custo). |
| **PLC** | Packet Loss Concealment | Técnica que disfarça perda de pacotes de áudio. |
| **VAD** | Voice Activity Detection | Detecção de atividade de voz (suprime silêncio para economizar banda). |
| **CNG** | Comfort Noise Generation | Geração de ruído de conforto durante silêncio. |
| **PTime** | Packetization Time | Duração de áudio por pacote RTP (tipicamente 20 ms). |

## 7. Qualidade de Serviço (QoS) e Rede

| Sigla / Termo | Significado | Descrição |
|---|---|---|
| **QoS** | Quality of Service | Conjunto de técnicas para priorizar tráfego de voz na rede. |
| **Jitter** | — | Variação do atraso entre pacotes; compensado por *jitter buffer*. |
| **Latência / RTT** | Round-Trip Time | Atraso da rede; para voz, idealmente < 150 ms (one-way). |
| **Packet Loss** | — | Perda de pacotes; acima de ~1% degrada a qualidade da voz. |
| **MOS** | Mean Opinion Score | Nota de qualidade de voz de 1 a 5 (≥ 4.0 é considerado bom). |
| **PESQ / POLQA** | — | Métodos objetivos de medição de qualidade de voz. |
| **DSCP / ToS** | Differentiated Services Code Point | Marcação de pacotes IP para priorização (voz geralmente EF/46). |
| **VLAN** | Virtual LAN | Rede local virtual; VLAN de voz separa o tráfego telefônico. |
| **NAT** | Network Address Translation | Tradução de endereços — grande causador de problemas de áudio unidirecional em SIP. |
| **STUN** | Session Traversal Utilities for NAT | Protocolo para descobrir o IP público atrás de NAT. |
| **TURN** | Traversal Using Relays around NAT | Relay de mídia quando o NAT impede conexão direta. |
| **ICE** | Interactive Connectivity Establishment | Framework que combina STUN/TURN para estabelecer mídia (usado no WebRTC). |
| **ALG** | Application Layer Gateway | Recurso de roteadores que "ajusta" pacotes SIP — o SIP ALG frequentemente causa problemas e costuma ser desativado. |
| **SLA** | Service Level Agreement | Acordo de nível de serviço (disponibilidade, MOS, tempo de reparo). |
| **ASR** | Answer Seizure Ratio | Percentual de chamadas completadas (atendidas / tentativas). |
| **ACD** | Average Call Duration | Duração média das chamadas (indicador de qualidade de rota). |
| **NER** | Network Effectiveness Ratio | Taxa de efetividade da rede (exclui não-atendimento do usuário). |
| **PDD** | Post Dial Delay | Tempo entre o fim da discagem e o início do ring. |
| **CPS** | Calls Per Second | Taxa de chamadas por segundo suportada por um tronco/plataforma. |
| **Canais Simultâneos** | — | Número de chamadas concorrentes contratadas em um SIP Trunk. |

## 8. Plataformas, Serviços e Negócio

| Sigla / Termo | Significado | Descrição |
|---|---|---|
| **URA / IVR** | Unidade de Resposta Audível / Interactive Voice Response | Atendimento automático com menus de voz ("digite 1 para..."). |
| **ACD (fila)** | Automatic Call Distributor | Distribuição automática de chamadas entre agentes de call center. |
| **CTI** | Computer Telephony Integration | Integração entre telefonia e sistemas (CRM, pop-up de tela, discadores). |
| **CDR** | Call Detail Record | Registro detalhado de cada chamada (origem, destino, duração) — base do billing. |
| **CEL** | Channel Event Logging | Log de eventos de canal do Asterisk (mais granular que o CDR). |
| **AGI** | Asterisk Gateway Interface | Interface do Asterisk para scripts externos controlarem o plano de discagem. |
| **AMI** | Asterisk Manager Interface | Interface de gerenciamento/eventos do Asterisk (TCP, porta 5038). |
| **ARI** | Asterisk REST Interface | API REST/WebSocket moderna para construir aplicações de voz sobre o Asterisk. |
| **Dialplan** | Plano de discagem | Lógica de roteamento de chamadas do PBX (no Asterisk, `extensions.conf`). |
| **PJSIP** | — | Stack SIP moderna do Asterisk (`chan_pjsip`), sucessora do `chan_sip`. |
| **CPaaS** | Communications Platform as a Service | Plataforma de comunicação por APIs (voz, SMS, vídeo). Ex.: Twilio, Vonage. |
| **UCaaS** | Unified Communications as a Service | Comunicações unificadas na nuvem (voz, chat, vídeo, presença). |
| **CCaaS** | Contact Center as a Service | Plataforma de contact center na nuvem. |
| **Billing** | — | Sistema de tarifação e faturamento de chamadas/serviços. |
| **Rating** | — | Cálculo do valor de cada chamada com base em tarifas e destinos. |
| **Interconexão** | — | Acordo técnico/comercial entre operadoras para troca de tráfego (no Brasil: VU-M, TU-RL, TU-RIU). |
| **VU-M** | Valor de Uso de rede Móvel | Tarifa de terminação em rede móvel no Brasil. |
| **Terminação (Termination)** | — | Entrega da chamada/SMS na rede de destino. |
| **Originação (Origination)** | — | Recebimento de chamadas da PSTN para a rede VoIP (DIDs). |
| **Wholesale** | — | Mercado atacadista de tráfego de voz/SMS entre operadoras e carriers. |
| **STFC** | Serviço Telefônico Fixo Comutado | Licença Anatel para telefonia fixa no Brasil. |
| **SMP** | Serviço Móvel Pessoal | Licença Anatel para telefonia móvel no Brasil. |
| **SCM** | Serviço de Comunicação Multimídia | Licença Anatel para serviços de dados/internet no Brasil. |
| **Anatel** | Agência Nacional de Telecomunicações | Órgão regulador das telecomunicações no Brasil. |
| **ITU / UIT** | International Telecommunication Union | Órgão da ONU que padroniza as telecomunicações (recomendações E.164, E.212, G.711 etc.). |
| **IETF** | Internet Engineering Task Force | Organização que padroniza protocolos da internet (SIP, RTP — via RFCs). |
| **GSMA** | GSM Association | Associação global das operadoras móveis. |
| **RFC** | Request for Comments | Documentos de padronização da IETF (ex.: RFC 3261 = SIP). |

## 9. Segurança em VoIP

| Sigla / Termo | Significado | Descrição |
|---|---|---|
| **Fraude de tráfego (Toll Fraud)** | — | Uso indevido de um PBX invadido para gerar chamadas pagas. |
| **IRSF** | International Revenue Share Fraud | Fraude com geração artificial de tráfego para números premium internacionais. |
| **Wangiri** | — | Golpe da "chamada perdida" que induz retorno para números tarifados. |
| **Robocall** | — | Chamadas automatizadas em massa, frequentemente abusivas. |
| **Fail2ban** | — | Ferramenta que bloqueia IPs após tentativas de invasão (muito usada com Asterisk). |
| **ACL** | Access Control List | Lista de controle de acesso (IPs permitidos/bloqueados). |
| **SIP Scanning** | — | Varredura automatizada em busca de servidores SIP vulneráveis (ex.: ferramenta "sipvicious"). |
| **Brute Force SIP** | — | Tentativa de adivinhar senhas de ramais por força bruta. |
| **TLS/SRTP** | — | Par de tecnologias para criptografar sinalização e mídia, respectivamente. |
| **VPN** | Virtual Private Network | Túnel seguro frequentemente usado para interligar PBXs e endpoints remotos. |

---

*Documento de referência criado para consulta rápida de terminologia VoIP, SIP Trunk, SMS e telefonia móvel.*
