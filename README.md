# Lab de VPN IPsec Site-to-Site no Cisco Packet Tracer

Laboratório prático de uma **VPN IPsec site-to-site** entre duas filiais, ligadas por um "ISP" que não conhece as redes internas. O README também funciona como uma **aula de IPsec**: antes da configuração, explico o que acontece em cada fase, e depois mostro as evidências do laboratório funcionando.

![Topologia do laboratório](https://github.com/guisyn/VPN-IPSEC/blob/main/TOPOLOGIA_VPNIPSEC.webp)

## Sumário

1. [Objetivo](#1-objetivo)
2. [Topologia e endereçamento](#2-topologia-e-endereçamento)
3. [Aula: fundamentos de IPsec](#3-aula-fundamentos-de-ipsec)
4. [Configuração passo a passo](#4-configuração-passo-a-passo)
5. [Verificação e evidências](#5-verificação-e-evidências)
6. [Problemas encontrados durante o lab](#6-problemas-encontrados-durante-o-lab)
7. [Limitações do Packet Tracer e o que mudaria em produção](#7-limitações-do-packet-tracer-e-o-que-mudaria-em-produção)
8. [Próximos passos](#8-próximos-passos)
9. [Estrutura do repositório](#9-estrutura-do-repositório)
10. [Glossário](#10-glossário)
11. [Referências](#11-referências)

---

## 1. Objetivo

- Estabelecer um túnel IPsec entre **R1** (Site A) e **R2** (Site B), sobre uma rede intermediária (**ISP**) que só roteia os links WAN.
- Permitir que `192.168.1.0/24` e `192.168.2.0/24` se comuniquem de forma **criptografada**.
- Provar que o tráfego entre as LANs só chega ao outro lado porque está **encapsulado e cifrado** (ESP).

**Ferramentas:** Cisco Packet Tracer 9.0, roteadores Cisco com interfaces GigabitEthernet 0/0 e 0/1 (ex.: 1941/2911), com o pacote de licença `securityk9`.

---

## 2. Topologia e endereçamento

```
PC0 ── Switch0 ── R1 ──────── ISP ──────── R2 ── Switch1 ── PC1
192.168.1.0/24     203.0.113.0/30   198.51.100.0/30     192.168.2.0/24
                   └────────── túnel IPsec (lógico) ──────────┘
```

| Dispositivo | Interface | Endereço | Função |
|---|---|---|---|
| R1 | Gi0/0 | `203.0.113.1/30` | WAN (crypto map aplicado aqui) |
| R1 | Gi0/1 | `192.168.1.1/24` | LAN do Site A |
| ISP | Gi0/0 | `203.0.113.2/30` | Link para R1 |
| ISP | Gi0/1 | `198.51.100.2/30` | Link para R2 |
| R2 | Gi0/1 | `198.51.100.1/30` | WAN (crypto map aplicado aqui) |
| R2 | Gi0/0 | `192.168.2.1/24` | LAN do Site B |
| PC0 | NIC | `192.168.1.2/24` | DHCP do R1 |
| PC1 | NIC | `192.168.2.2/24` | DHCP do R2 |

O **ISP não tem rotas** para as redes `192.168.x.x`. Isso é proposital: se o ping entre as LANs funciona, é porque o pacote viaja encapsulado dentro de um pacote entre `203.0.113.1` e `198.51.100.1`, que o ISP sabe rotear.

### Evidência do endereçamento

R1:
![Endereçamento R1](https://github.com/guisyn/VPN-IPSEC/blob/main/CRYPTOCONFIG_R1.webp)

ISP:
![Endereçamento ISP]([https://github.com/guisyn/VPN-IPSEC/blob/main/IPCONFIG_ISP.html](https://github.com/guisyn/VPN-IPSEC/blob/main/IPCONFIG_ISP.png))

R2:
![Endereçamento R2](https://github.com/guisyn/VPN-IPSEC/blob/main/IPCONFIG_R2.webp)

---

## 3. Aula: fundamentos de IPsec

### 3.1 O que é IPsec e que problema resolve

IPsec é um conjunto de protocolos que protege o tráfego IP na **camada 3**. Ele entrega quatro garantias:

| Garantia | Significado | Quem entrega |
|---|---|---|
| **Confidencialidade** | Ninguém no caminho consegue ler o conteúdo | Criptografia (AES, 3DES...) |
| **Integridade** | O pacote não foi alterado no caminho | HMAC (SHA, MD5...) |
| **Autenticação da origem** | O outro lado é quem diz ser | PSK ou certificados |
| **Anti-replay** | Um pacote capturado não pode ser reenviado depois | Número de sequência |

Sem VPN, o ping entre `192.168.1.2` e `192.168.2.2` nem sairia do R1: o ISP não tem rota para essas redes. Com a VPN, o R1 **embrulha** o pacote original em um novo pacote cujo destino é o R2, algo que o ISP entende.

### 3.2 As peças do IPsec

| Peça | Papel |
|---|---|
| **IKE / ISAKMP** | Protocolo de **negociação**: combina algoritmos, autentica os peers e troca chaves. Usa UDP 500. |
| **ESP** (Encapsulating Security Payload) | Protocolo que **transporta os dados cifrados** (cifra + integridade). IP protocolo 50. |
| **AH** (Authentication Header) | Só autentica e garante integridade, **sem cifrar**. IP protocolo 51. Raro na prática. |
| **SA** (Security Association) | "Contrato" entre os peers: algoritmos, chaves, lifetime. Cada SA tem um identificador, o **SPI**. |
| **Diffie-Hellman (DH)** | Permite que os dois lados gerem uma chave secreta compartilhada sem enviá-la pela rede. |

Portas e protocolos que o firewall precisa liberar entre os peers:

| Tráfego | Protocolo |
|---|---|
| Negociação IKE | UDP 500 |
| IKE com NAT-Traversal | UDP 4500 |
| Dados cifrados | ESP (IP protocolo 50) |

### 3.3 Visão geral: duas fases

```mermaid
sequenceDiagram
    participant PC0
    participant R1
    participant ISP
    participant R2
    participant PC1

    PC0->>R1: ping 192.168.2.2 (casa com a ACL: tráfego interessante)
    Note over R1: Ainda não há SA, então inicia o IKE
    R1->>R2: Fase 1: negocia o canal seguro (UDP 500, via ISP)
    R2->>R1: Fase 1: ISAKMP SA estabelecida (QM_IDLE)
    R1->>R2: Fase 2: negocia as SAs do IPsec (Quick Mode)
    R2->>R1: Fase 2: IPsec SAs estabelecidas
    PC0->>R1: ping seguinte
    R1->>R2: ESP (ICMP cifrado dentro de 203.0.113.1 → 198.51.100.1)
    R2->>PC1: ICMP original entregue
    Note over ISP: O ISP só vê IP + ESP, nunca o ICMP interno
```

- **Fase 1** cria um canal seguro **entre os dois roteadores** (para proteger a própria negociação).
- **Fase 2** usa esse canal para negociar as SAs que vão proteger o **tráfego dos usuários**.

### 3.4 Fase 1: IKE SA (ISAKMP)

**Objetivo:** os dois peers se autenticam e criam um canal de controle seguro.

O que é negociado (no IOS, dentro de `crypto isakmp policy`):

| Parâmetro | No lab | Para que serve |
|---|---|---|
| **E**ncryption | `aes 256` | Cifra o canal de controle |
| **H**ash | `sha` (padrão) | Integridade e autenticação das mensagens |
| **A**uthentication | `pre-share` | Como os peers provam quem são (chave pré-compartilhada) |
| **G**roup (Diffie-Hellman) | `2` | Tamanho do grupo DH usado para gerar a chave |
| **L**ifetime | `86400` s (padrão) | Tempo de vida da SA da Fase 1 (24 h) |

Os dois lados precisam ter **ao menos uma política idêntica**. Se nenhuma casar, a Fase 1 falha.

**Modos de operação:**

| Modo | Mensagens | Observação |
|---|---|---|
| **Main Mode** | 6 | Mais seguro: esconde as identidades. É o usado entre peers com IP fixo, como aqui. |
| **Aggressive Mode** | 3 | Mais rápido, porém expõe a identidade. Típico de VPNs de acesso remoto antigas. |

**Main Mode em três pares de mensagens:**

1. **MM1–MM2:** negociam a política (cifra, hash, autenticação, DH, lifetime).
2. **MM3–MM4:** trocam valores Diffie-Hellman e *nonces*, e cada lado calcula a mesma chave secreta.
3. **MM5–MM6:** já cifrados, trocam identidades e se autenticam com a PSK.

No `show crypto isakmp sa`, o estado avança por `MM_NO_STATE`, `MM_SA_SETUP`, `MM_KEY_EXCH`, `MM_KEY_AUTH` e chega em **`QM_IDLE`**. Esse estado significa que a Fase 1 terminou e a SA está pronta para o Quick Mode (Fase 2).

> **Resultado da Fase 1:** uma única SA ISAKMP, **bidirecional**, que protege só a negociação. Nenhum dado de usuário passa por ela.

### 3.5 Fase 2: IPsec SA (Quick Mode)

**Objetivo:** negociar como o **tráfego dos usuários** será protegido.

Esta fase é negociada em **3 mensagens (Quick Mode)**, dentro do canal cifrado da Fase 1. Nela os peers combinam:

| Item | No lab | Explicação |
|---|---|---|
| **Protocolo** | ESP | Cifra e autentica. |
| **Cifra** | `esp-aes 256` | Algoritmo que cifra o payload. |
| **Integridade** | `esp-sha-hmac` | HMAC que protege contra adulteração. |
| **Modo** | Tunnel (padrão) | O pacote original inteiro é encapsulado. |
| **Tráfego a proteger** | ACL `VPN-TRAFEGO` | Só o que casar com a ACL entra no túnel. |
| **Lifetime** | 3600 s / 4608000 KB (padrão) | Renegociação periódica das chaves. |
| **PFS** | Desligado (`PFS (Y/N): N`) | Se ligado, faz um novo DH a cada renegociação. |

> **Resultado da Fase 2:** **duas** IPsec SAs, uma para cada direção (*inbound* e *outbound*), cada uma com seu **SPI**. É por isso que o `show crypto ipsec sa` mostra `inbound esp sas` e `outbound esp sas`.

### 3.6 Tráfego interessante (a ACL do crypto map)

A ACL do IPsec **não filtra** pacotes: ela **seleciona o que será protegido**.

```
R1:  permit ip 192.168.1.0 0.0.0.255 192.168.2.0 0.0.0.255
R2:  permit ip 192.168.2.0 0.0.0.255 192.168.1.0 0.0.0.255
```

- Pacote casou com a ACL e há SA: é cifrado e enviado em ESP.
- Pacote casou com a ACL e **não** há SA: o roteador dispara o IKE (por isso o primeiro ping costuma falhar).
- Pacote não casou: segue como tráfego normal, sem cifrar.

As ACLs dos dois lados precisam ser **espelhadas** (origem e destino invertidos). Esse foi um dos erros reais deste lab, descrito na [seção 6](#6-problemas-encontrados-durante-o-lab).

### 3.7 Modo túnel vs. modo transporte

| | Modo túnel | Modo transporte |
|---|---|---|
| O que protege | O **pacote IP inteiro** (cabeçalho + dados) | Só o **payload** |
| Novo cabeçalho IP | Sim | Não |
| Uso típico | VPN site-to-site | Comunicação host a host |
| Neste lab | Sim | Não |

### 3.8 O que acontece com o pacote (encapsulamento ESP em modo túnel)

Pacote original (PC0 → PC1):

```
┌───────────────────────────────┬──────────┐
│ IP: 192.168.1.2 → 192.168.2.2 │   ICMP   │
└───────────────────────────────┴──────────┘
```

Depois do R1 (ESP em modo túnel):

```
┌─────────────────────────────┬───────────┬─────────────────────────────────────────────┬─────────┐
│ Novo IP: 203.0.113.1        │ Cabeçalho │ ▒▒▒▒ CIFRADO ▒▒▒▒                           │ ICV     │
│        → 198.51.100.1       │ ESP       │ IP original + ICMP + padding + next header  │ (HMAC)  │
│ (protocolo 50)              │ SPI + seq │                                             │         │
└─────────────────────────────┴───────────┴─────────────────────────────────────────────┴─────────┘
         ↑ o ISP lê só isto
```

O ISP só enxerga o cabeçalho externo (`203.0.113.1 → 198.51.100.1`, protocolo ESP). Os endereços `192.168.x.x` e o conteúdo ficam dentro da parte cifrada. O R2 remove o envelope, valida o HMAC, decifra e entrega o pacote original ao PC1.

---

## 4. Configuração passo a passo

As configurações completas estão em [`configs/`](configs/). Abaixo, o raciocínio de cada bloco.

### 4.1 Pré-requisitos

1. **Licença `securityk9`** (nos modelos 1941/2911 do PT), senão os comandos `crypto` não aparecem:

   ```
   license boot module c1900 technology-package securityk9   ! 1941
   license boot module c2900 technology-package securityk9   ! 2901/2911/2921
   end
   write memory
   reload
   ```
   Confirme com `show version` (tabela *Technology Package License*).

2. **Conectividade básica:** IPs, rotas default em R1 e R2 apontando para o ISP, e o R1 pingando a WAN do R2 (`ping 198.51.100.1`). **Sem isso, o IKE nunca negocia.**

### 4.2 Fase 1: política ISAKMP e chave (R1)

```
crypto isakmp policy 10
 encryption aes 256
 hash sha
 authentication pre-share
 group 2
 lifetime 86400
crypto isakmp key ccna address 198.51.100.1
```

A chave `ccna` é de **teste**, usada só neste laboratório. O `address` é o IP do **peer** (a WAN do R2).

### 4.3 Fase 2: transform-set, ACL e crypto map (R1)

```
crypto ipsec transform-set TS esp-aes 256 esp-sha-hmac

ip access-list extended VPN-TRAFEGO
 permit ip 192.168.1.0 0.0.0.255 192.168.2.0 0.0.0.255

crypto map CMAP 10 ipsec-isakmp
 set peer 198.51.100.1
 set transform-set TS
 match address VPN-TRAFEGO

interface GigabitEthernet0/0
 crypto map CMAP
```

O `crypto map` junta tudo (peer, transform-set e ACL) e é aplicado na **interface WAN**, a que "enxerga" o peer.

### 4.4 R2 (espelho)

Mesma política ISAKMP e mesmo transform-set. Mudam só:

| Item | R1 | R2 |
|---|---|---|
| `crypto isakmp key ... address` | `198.51.100.1` | `203.0.113.1` |
| `set peer` | `198.51.100.1` | `203.0.113.1` |
| ACL | `192.168.1.0 → 192.168.2.0` | `192.168.2.0 → 192.168.1.0` |
| Interface do crypto map | Gi0/0 | Gi0/1 |

### 4.5 Configuração lado a lado

R1:
![Configuração crypto do R1](https://github.com/guisyn/VPN-IPSEC/blob/main/CRYPTOCONFIG_R1.webp)

R2:
![Configuração crypto do R2](https://github.com/guisyn/VPN-IPSEC/blob/main/CRYPTOCONFIG_R2.webp)

O que estas imagens provam: a PSK é a mesma nos dois lados, cada roteador aponta para o peer correto, o transform-set é igual, e as ACLs estão **espelhadas**. No R1, a ACL já mostra `(3 match(es))`, ou seja, houve tráfego interessante.

---

## 5. Verificação e evidências

### 5.1 Ping com negociação do túnel

PC0 pingando `192.168.2.1` (a interface LAN do R2): a primeira rodada falha por completo e a segunda responde após dois timeouts.

![Ping PC0 com negociação](https://github.com/guisyn/VPN-IPSEC/blob/main/IPCONFIG_ISP.webp)

Os timeouts iniciais **não são um erro**: o primeiro pacote casa com a ACL, não há SA, e o roteador o descarta enquanto roda a Fase 1 e a Fase 2. Quando as SAs existem, os pings seguintes passam cifrados.

### 5.2 Ping e tracert PC1 → PC0

![Ping e tracert do PC1](https://github.com/guisyn/VPN-IPSEC/blob/main/TRACEROUTE.webp)

- **4/4 respostas, 0% de perda**, entre `192.168.2.2` e `192.168.1.2`.
- **TTL = 126:** o pacote de resposta sai do PC0 com TTL 128 e passa por R1 e R2, perdendo 1 em cada. O ISP **não decrementa o TTL interno** porque o pacote original está cifrado dentro do ESP.
- **Tracert:** o primeiro salto é `192.168.2.1` (R2), e o destino responde no terceiro. Em nenhum salto aparecem `203.0.113.2` ou `198.51.100.2` (as interfaces do ISP): na visão da LAN, o ISP não existe. O salto 2 (`* * *`) não respondeu; é uma particularidade do simulador com tráfego gerado pelo próprio roteador, e o trace termina normalmente.

### 5.3 Fase 1 ativa: `show crypto isakmp sa`

```
show crypto isakmp sa
```

Saída esperada (formato aproximado, pode variar no PT):

```
dst             src             state          conn-id status
198.51.100.1    203.0.113.1     QM_IDLE           1001 ACTIVE
```

`QM_IDLE` + `ACTIVE` indicam que a Fase 1 está concluída.

> **Print pendente:** `images/09-isakmp-sa-r1.png` e `images/10-isakmp-sa-r2.png`
>
> <!-- ![ISAKMP SA no R1](images/09-isakmp-sa-r1.png) -->
> <!-- ![ISAKMP SA no R2](images/10-isakmp-sa-r2.png) -->

### 5.4 Fase 2 ativa e tráfego cifrado: `show crypto ipsec sa`

```
show crypto ipsec sa
```

O que observar:

| Campo | O que deve aparecer |
|---|---|
| `current_peer` | `198.51.100.1` (no R1) / `203.0.113.1` (no R2) |
| `local ident` / `remote ident` | As duas redes `/24` da ACL |
| `#pkts encrypt` / `#pkts decrypt` | **Maiores que zero** e crescendo a cada ping |
| `inbound esp sas` / `outbound esp sas` | Um SPI para cada direção |

Para uma demonstração limpa, rode `clear crypto sa` nos dois roteadores, confira o contador em zero, faça alguns pings e rode o comando de novo.

> **Print pendente:** `images/11-ipsec-sa-r1.png` (e do R2)
>
> <!-- ![IPsec SA no R1](images/11-ipsec-sa-r1.png) -->

### 5.5 Crypto map aplicado na WAN

```
show crypto map
```

Deve mostrar `Interfaces using crypto map CMAP`, com **Gi0/0** no R1 e **Gi0/1** no R2.

> **Print pendente:** `images/12-crypto-map-r1.png` e `images/13-crypto-map-r2.png`
>
> <!-- ![Crypto map R1](images/12-crypto-map-r1.png) -->

### 5.6 A prova visual: pacotes ESP no ISP (modo Simulation)

No Packet Tracer, entre no modo **Simulation**, filtre por ICMP, ISAKMP e ESP, envie um ping do PC0 ao PC1 e clique nos pacotes que passam pelo **ISP**. No *PDU Information*, o pacote entre as WANs aparece como **ESP** (`203.0.113.1 → 198.51.100.1`), e não como ICMP entre `192.168.x.x`. Os pacotes ISAKMP aparecem antes, durante a negociação.

> **Print pendente:** `images/14-simulation-esp.png` e `images/15-simulation-isakmp.png`
>
> <!-- ![Pacote ESP no ISP](images/14-simulation-esp.png) -->

### 5.7 O ISP não conhece as LANs

```
show ip route      ! no ISP
```

Só devem aparecer as redes conectadas `203.0.113.0/30` e `198.51.100.0/30`.

> **Print pendente:** `images/16-isp-rotas.png`
>
> <!-- ![Rotas do ISP](images/16-isp-rotas.png) -->

---

## 6. Problemas encontrados durante o lab

Registro dos erros reais deste projeto, que servem como checklist de troubleshooting:

| Sintoma | Causa | Como diagnosticar / corrigir |
|---|---|---|
| Comandos `crypto` não existem | Licença `securityk9` ausente, módulo errado para o modelo, ou sem `write memory` + `reload` | `show version` → tabela de licenças. Use `c1900` no 1941 e `c2900` no 2901/2911. |
| Peer inalcançável | O peer foi configurado com o IP do ISP em vez do IP do outro roteador | Cada lado aponta para a **WAN do outro roteador**, não para o `.2` do ISP. |
| R2 não negocia, mesmo com R1 correto | R2 sem rota default (`Gateway of last resort is not set`) | `show ip route` → `ip route 0.0.0.0 0.0.0.0 198.51.100.2` |
| Túnel não sobe com R1 tentando iniciar | **ACL do R2 igual à do R1** (não espelhada) | `show access-lists` nos dois lados: origem e destino devem estar invertidos. |
| Crypto map sem efeito | Aplicado na interface da LAN, ou em interface errada | `show crypto map` → *Interfaces using crypto map* deve ser a WAN. |
| Primeiros pings com timeout | Comportamento normal: o IKE está negociando | Repita o ping; os seguintes respondem. |

Comandos úteis de diagnóstico:

```
show crypto isakmp sa
show crypto ipsec sa
show crypto map
show access-lists
debug crypto isakmp      ! desligue com: undebug all
debug crypto ipsec
clear crypto sa          ! derruba as SAs para demonstrar a renegociação
```

---

## 7. Limitações do Packet Tracer e o que mudaria em produção

O PT só implementa um subconjunto do IPsec. Em um ambiente real, as escolhas deste lab seriam mais fortes:

| Neste lab (PT) | Em produção |
|---|---|
| IKEv1 | **IKEv2** (mais simples, mais robusto, melhor com NAT-T e mobilidade) |
| DH grupo 2 (1024 bits) | Grupo 14 ou superior, ou curvas elípticas (19/20) |
| HMAC-SHA1 | SHA-256 ou superior |
| AES-CBC + HMAC | AES-GCM (cifra e autentica em um só algoritmo) |
| Chave pré-compartilhada simples (`ccna`) | PSK longa e aleatória, ou **certificados (PKI)** |
| PFS desligado | PFS ligado |
| Crypto map | **VTI** ou **DMVPN**, que permitem rodar protocolos de roteamento pelo túnel |
| Sem NAT no caminho | NAT-T (UDP 4500) quando houver NAT |

---

## 8. Próximos passos

- [ ] **GRE sobre IPsec + BGP:** cria uma interface de túnel e permite rodar BGP (ou OSPF/EIGRP) com IPs de túnel. O crypto map passa a proteger o protocolo GRE (`permit gre host ... host ...`).
- [ ] Trocar o crypto map por **VTI** (`tunnel mode ipsec ipv4`), se a versão do PT suportar.
- [ ] Adicionar um **NAT** no caminho e observar o NAT-T.
- [ ] Migrar para GNS3/EVE-NG ou Linux (strongSwan) para testar IKEv2, certificados e algoritmos modernos.

---

## 9. Estrutura do repositório

```
.
├── README.md
├── VPN-IPSEC.pkt          # arquivo do Packet Tracer (adicione aqui)
├── configs/
│   ├── R1.txt
│   ├── R2.txt
│   └── ISP.txt
└── images/
    ├── 01-topologia.png
    ├── 02-enderecamento-r1.png
    ├── 03-enderecamento-isp.png
    ├── 04-enderecamento-r2.png
    ├── 05-crypto-r1.png
    ├── 06-crypto-r2.png
    ├── 07-ping-pc0-negociacao.png
    └── 08-ping-tracert-pc1.png
```

---

## 10. Glossário

| Termo | Definição |
|---|---|
| **SA** | Security Association: acordo unidirecional (ou bidirecional, no caso da IKE SA) com algoritmos e chaves. |
| **SPI** | Security Parameter Index: número que identifica uma SA dentro do pacote ESP. |
| **ISAKMP** | Framework de gerenciamento de SAs e chaves; o IKE roda sobre ele. |
| **IKE** | Internet Key Exchange: protocolo de negociação e autenticação. |
| **ESP** | Protocolo que cifra e autentica os dados (IP protocolo 50). |
| **AH** | Protocolo que só autentica (IP protocolo 51). |
| **DH** | Diffie-Hellman: gera um segredo compartilhado sem transmiti-lo. |
| **PFS** | Perfect Forward Secrecy: cada renegociação usa um DH novo, então a quebra de uma chave não expõe as anteriores. |
| **PSK** | Pre-Shared Key: segredo configurado manualmente nos dois peers. |
| **Transform-set** | Combinação de protocolo, cifra e integridade da Fase 2. |
| **Crypto map** | Estrutura que vincula peer, transform-set e ACL a uma interface. |
| **Tráfego interessante** | Tráfego que casa com a ACL do crypto map e deve ser protegido. |
| **NAT-T** | NAT Traversal: encapsula o ESP em UDP 4500 para atravessar NAT. |

---

## 11. Referências

- RFC 4301: Security Architecture for the Internet Protocol
- RFC 4303: IP Encapsulating Security Payload (ESP)
- RFC 4302: IP Authentication Header (AH)
- RFC 2408 / RFC 2409: ISAKMP e IKE (versão 1)
- RFC 7296: Internet Key Exchange Protocol Version 2 (IKEv2)
- RFC 3947 / RFC 3948: NAT-Traversal no IKE e encapsulamento UDP do ESP

> **Aviso:** laboratório educacional. A chave `ccna` e os endereços de documentação (`203.0.113.0/24` e `198.51.100.0/24`, reservados pela RFC 5737) são de teste.
