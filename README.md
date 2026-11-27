# Rede Corporativa Segmentada — VLAN, OSPF, ACL, NAT/PAT e Hardening (Cisco Packet Tracer)

Laboratório de rede corporativa simulado no Cisco Packet Tracer, com sede, filial e internet simulada. O ambiente foi projetado com foco em segmentação (VLANs), roteamento dinâmico (OSPF multiárea), segurança de acesso (ACL), saída para a internet (NAT/PAT) e endurecimento dos equipamentos (SSH, port security e portas sem uso desligadas). O endereçamento foi planejado com VLSM, e cada etapa e teste está documentado com evidências.

---

## Estado do Laboratório e Convenção dos Prints

O laboratório foi construído em fases, e os prints seguem essa ordem cronológica. Os arquivos de `configs/` e o `lab-vlan-ospf-nat.pkt` refletem o estado final, depois do hardening.

| Fase        | Prefixo dos prints     | O que documenta                                               | Estado da rede nessa fase                          |
|-------------|------------------------|---------------------------------------------------------------|----------------------------------------------------|
| Base        | `etapaN-` e `testeNN-` | Montagem passo a passo (etapas 3 a 8) e a matriz de 12 testes | ACL com 3 regras deny, sem SSH e sem port security |
| Hardening 1 | `seg01-`               | ACL ampliada para proteger os links entre roteadores          | ACL com 6 regras deny (linhas 35 a 37 adicionadas) |
| Hardening 2 | `seg02-`               | SSH no lugar de Telnet, restrito a Admin e TI                 | Acesso remoto aos roteadores somente por SSH v2    |
| Hardening 3 | `seg03-`               | Port security nos switches e portas sem uso desligadas        | Estado final                                       |

---

## Arquitetura da Rede

```mermaid
graph TD
    subgraph Sede["Sede (192.168.10.0/24 dividida com VLSM)"]
        PCADMIN["PC-ADMIN<br/>VLAN 10 - 192.168.10.10"]
        PCTI["PC-TI<br/>VLAN 20 - 192.168.10.74"]
        PCVISIT["PC-VISITANTES<br/>VLAN 30 - 192.168.10.100"]
        SW1["SW1 (2960)<br/>Trunk 802.1Q: VLANs 10, 20 e 30"]
        R1["R1 (2911)<br/>Router-on-a-stick<br/>ACL BLOQUEIA-VISITANTES (in)"]
    end

    subgraph Backbone["Backbone - OSPF Área 0"]
        R2["R2 (2911) - ABR<br/>NAT/PAT + rota padrão"]
    end

    subgraph Filial["Filial - OSPF Área 1 (192.168.20.0/26)"]
        R3["R3 (2911)"]
        SW2["SW2 (2960)"]
        PCFIL["PC-FILIAL<br/>192.168.20.10"]
    end

    ISP["ISP (2911)<br/>Loopback 198.51.100.1"]
    Internet(("Internet simulada"))

    PCADMIN ---|"fa0/1"| SW1
    PCTI ---|"fa0/2"| SW1
    PCVISIT ---|"fa0/3"| SW1
    SW1 ---|"SW1 g0/1 a R1 g0/0<br/>Trunk 802.1Q"| R1
    R1 ---|"R1 g0/1 a R2 g0/0<br/>10.0.0.0/30 (Área 0)"| R2
    R2 ---|"R2 g0/1 a R3 g0/0<br/>10.0.0.4/30 (Área 1)"| R3
    R3 ---|"R3 g0/1 a SW2 g0/1"| SW2
    SW2 ---|"fa0/1"| PCFIL
    R2 ---|"R2 g0/2 a ISP g0/0<br/>203.0.113.0/30 (NAT outside)"| ISP
    ISP --- Internet
```

---

## Inventário de Rede

Ferramentas: Cisco Packet Tracer, roteadores Cisco 2911 (IOS 15.1) e switches Cisco 2960 (IOS 15.0).

| Equipamento | Modelo      | Interfaces e Endereços                                                                                | Função Principal                                                  |
|-------------|-------------|-------------------------------------------------------------------------------------------------------|-------------------------------------------------------------------|
| **R1**      | Router 2911 | `g0/0.10` 192.168.10.1/26, `g0/0.20` 192.168.10.65/27, `g0/0.30` 192.168.10.97/28, `g0/1` 10.0.0.1/30 | Gateway das VLANs, OSPF (área 0), ACL dos visitantes e SSH        |
| **R2**      | Router 2911 | `g0/0` 10.0.0.2/30, `g0/1` 10.0.0.5/30, `g0/2` 203.0.113.1/30                                         | ABR do OSPF, rota padrão, NAT/PAT e SSH                           |
| **R3**      | Router 2911 | `g0/0` 10.0.0.6/30, `g0/1` 192.168.20.1/26                                                            | Gateway da filial, OSPF (área 1) e SSH                            |
| **ISP**     | Router 2911 | `g0/0` 203.0.113.2/30, `Loopback0` 198.51.100.1/32                                                    | Internet simulada (destino dos testes)                            |
| **SW1**     | Switch 2960 | `fa0/1` VLAN 10, `fa0/2` VLAN 20, `fa0/3` VLAN 30, `g0/1` trunk                                       | Acesso e trunk da sede, port security, portas sem uso na VLAN 999 |
| **SW2**     | Switch 2960 | `fa0/1` PC-FILIAL, `g0/1` para o R3 (VLAN padrão)                                                     | Acesso da filial, port security, portas sem uso na VLAN 999       |

### Conexões Físicas

| Origem    | Destino       | Cabo          |
|-----------|---------------|---------------|
| R1 g0/0   | SW1 g0/1      | Cobre direto  |
| R1 g0/1   | R2 g0/0       | Cobre cruzado |
| R2 g0/1   | R3 g0/0       | Cobre cruzado |
| R2 g0/2   | ISP g0/0      | Cobre cruzado |
| R3 g0/1   | SW2 g0/1      | Cobre direto  |
| SW1 fa0/1 | PC-ADMIN      | Cobre direto  |
| SW1 fa0/2 | PC-TI         | Cobre direto  |
| SW1 fa0/3 | PC-VISITANTES | Cobre direto  |
| SW2 fa0/1 | PC-FILIAL     | Cobre direto  |

### Plano de Endereçamento

| Rede                   | Endereço         | Gateway / Uso      | Hosts Úteis |
|------------------------|------------------|--------------------|-------------|
| VLAN 10 Administrativo | 192.168.10.0/26  | 192.168.10.1 (R1)  | 62          |
| VLAN 20 TI             | 192.168.10.64/27 | 192.168.10.65 (R1) | 30          |
| VLAN 30 Visitantes     | 192.168.10.96/28 | 192.168.10.97 (R1) | 14          |
| LAN da filial          | 192.168.20.0/26  | 192.168.20.1 (R3)  | 62          |
| R1 a R2 (área 0)       | 10.0.0.0/30      | R1 .1 e R2 .2      | 2           |
| R2 a R3 (área 1)       | 10.0.0.4/30      | R2 .5 e R3 .6      | 2           |
| R2 ao ISP              | 203.0.113.0/30   | R2 .1 e ISP .2     | 2           |

O link com o ISP (203.0.113.0/24) e a loopback do ISP (198.51.100.0/24) usam faixas reservadas para documentação (RFC 5737), que nunca são roteadas na internet real e por isso são seguras para simulações.

### Hosts de Teste

| PC            | IP             | Máscara         | Gateway       |
|---------------|----------------|-----------------|---------------|
| PC-ADMIN      | 192.168.10.10  | 255.255.255.192 | 192.168.10.1  |
| PC-TI         | 192.168.10.74  | 255.255.255.224 | 192.168.10.65 |
| PC-VISITANTES | 192.168.10.100 | 255.255.255.240 | 192.168.10.97 |
| PC-FILIAL     | 192.168.20.10  | 255.255.255.192 | 192.168.20.1  |

---

## Destaques Técnicos e Boas Práticas

- Roteamento entre VLANs (router-on-a-stick): o SW1 entrega um trunk 802.1Q ao R1 com apenas as VLANs 10, 20 e 30 permitidas (allowed vlan). O R1 usa uma subinterface por VLAN, e cada uma é o gateway da sua rede.
- Endereçamento com VLSM: o bloco 192.168.10.0 foi dividido em redes de tamanhos diferentes (/26, /27 e /28), ajustadas ao número de hosts de cada VLAN, e os links entre roteadores usam /30 para não desperdiçar endereços.
- OSPF multiárea com ABR: R1 na área 0, R3 na área 1 e o R2 como ABR entre elas. Os router-id foram fixados manualmente (1.1.1.1, 2.2.2.2 e 3.3.3.3) e as interfaces de LAN são passive-interface: anunciam suas redes sem formar vizinhança com ninguém.
- Saída para a internet com NAT/PAT: o R2 traduz as redes internas para 203.0.113.1 com overload, controlado pela ACL padrão NAT-INTERNO. A rota padrão para o ISP é divulgada aos demais roteadores com default-information originate, então R1 e R3 não precisam de rota estática.
- Segurança na origem: a ACL dos visitantes é aplicada na entrada da subinterface da VLAN 30, para barrar o tráfego antes que ele percorra a rede.
- Acesso administrativo seguro: SSH v2 no lugar de Telnet, restrito por ACL às VLANs Administrativo e TI, com usuário local, banner e exec-timeout.
- Hardening dos switches: portas sem uso desligadas e isoladas na VLAN 999, e port security com MAC sticky nas portas de acesso.
- Documentação e versionamento: a configuração de cada equipamento está em `configs/`, todas as credenciais são fictícias e cada etapa e teste tem um print em `docs/prints/`.

---

## Isolamento de Visitantes (ACL Estendida)

A regra do laboratório é simples: a VLAN de visitantes acessa a internet, mas não as redes internas nem a infraestrutura. A ACL BLOQUEIA-VISITANTES no R1 implementa isso:

```text
ip access-list extended BLOQUEIA-VISITANTES
 10 deny ip 192.168.10.96 0.0.0.15 192.168.10.0 0.0.0.63
 20 deny ip 192.168.10.96 0.0.0.15 192.168.10.64 0.0.0.31
 30 deny ip 192.168.10.96 0.0.0.15 192.168.20.0 0.0.0.63
 35 deny ip 192.168.10.96 0.0.0.15 10.0.0.0 0.0.0.3
 36 deny ip 192.168.10.96 0.0.0.15 10.0.0.4 0.0.0.3
 37 deny ip 192.168.10.96 0.0.0.15 203.0.113.0 0.0.0.3
 40 permit ip any any
!
interface g0/0.30
 ip access-group BLOQUEIA-VISITANTES in
```

- Evolução da ACL: as linhas 10 a 30 protegem as redes de usuários (versão base). As linhas 35 a 37 foram inseridas na fase seg01 para proteger também os links entre roteadores e o link com o ISP. Os saltos de numeração (30, 35, 36, 37, 40) permitiram inserir regras sem recriar a ACL. O `configs/r1.txt` já traz esses números explícitos, então a ACL reaplicada fica idêntica à documentada.
- Ordem das regras: a ACL é lida de cima para baixo e a primeira regra que casa decide. Por isso os deny vêm antes do permit ip any any. Sem o permit final, o deny implícito do fim da ACL bloquearia também a internet.
- ACL estendida: foi escolhida porque filtra por origem e destino. Uma ACL padrão só olha a origem e não separaria "visitante para a internet" de "visitante para a sede".
- O que continua liberado de propósito: o gateway dos visitantes (192.168.10.97) e a loopback do ISP (198.51.100.1), que representa a internet.
- Isolamento em ida e volta: a ACL é stateless e avalia só o que entra pela g0/0.30. Quando o PC-ADMIN pinga um visitante, o pedido chega ao destino, mas a resposta do visitante é descartada na entrada da subinterface. Para protocolos que dependem de resposta (ping, TCP), o efeito prático é um bloqueio nos dois sentidos. Tráfego unidirecional (UDP sem resposta) iniciado pelo lado interno ainda chegaria ao visitante. Impedir isso exigiria uma ACL de saída na g0/0.30 ou um firewall stateful.
- Por que os testes 5 a 7 e o teste 8 se comportam diferente: nos testes 5 a 7 o pacote do visitante é negado na entrada, e o R1 devolve um ICMP unreachable ao próprio visitante (Destination host unreachable, vindo de 192.168.10.97). No teste 8 quem é negada é a resposta do visitante, então o ICMP de erro volta para o visitante e o PC-ADMIN não recebe nada (Request timed out). No show access-lists, a linha 10 acumulou mais matches que as outras (18 contra 8), coerente com essas respostas barradas.

---

## Hardening dos Equipamentos

### Roteadores (R1, R2 e R3): SSH

- Usuário local admin, enable secret e service password-encryption.
- ip domain-name lab.local e chave RSA de 1024 bits, necessários para o SSH v2.
- Linhas VTY com transport input ssh, login local e exec-timeout 5 0.
- ACL padrão VTY-ADMIN aplicada como access-class nas VTYs: só 192.168.10.0/26 (Admin) e 192.168.10.64/27 (TI) conseguem abrir sessão.
- Banner de aviso e exec-timeout também na console.

### Switches (SW1 e SW2): portas e acesso

- Todas as portas sem uso em shutdown e na VLAN 999 (PORTAS-SEM-USO), fora da VLAN 1.
- Port security nas portas de acesso: máximo de 1 MAC, MAC sticky e violação em shutdown.
- VTY fechadas (transport input none): o acesso aos switches é pela console, com login local.

### Credenciais do laboratório

Usuário admin e senha cisco123, fictícias e usadas somente neste laboratório. Nos arquivos de `configs/` a senha aparece em texto para facilitar a reprodução, e o IOS a guarda como hash. Nunca reutilize essa senha em equipamentos reais.

---

## Evidências de Operação

### Topologia no Packet Tracer

![Topologia](docs/topologia.png)

### VLANs e Trunk (SW1)

![show vlan brief no SW1](docs/prints/etapa3-sw1-show-vlan-brief.png)

![show interfaces trunk no SW1](docs/prints/etapa3-sw1-show-interfaces-trunk.png)

- VLANs 10, 20 e 30 com os nomes e as portas corretos, e a Gig0/1 fora da lista da VLAN 1 por estar em trunk ativo. (Print do estado base: as portas sem uso ainda estavam na VLAN 1.)
- Trunk em trunking com as VLANs 10, 20 e 30 permitidas, ativas e em forwarding.

### Conectividade entre VLANs, filial e internet (PC-ADMIN)

![Pings do PC-ADMIN](docs/prints/teste01-02-03-ping-admin.png)

- Ping para o PC-TI com TTL 127 (um roteador no caminho), para a filial com TTL 125 (R1, R2 e R3) e para a loopback do ISP com TTL 253.

### Vizinhança OSPF (R2)

![show ip ospf neighbor no R2](docs/prints/teste09-r2-show-ip-ospf-neighbor.png)

- Dois vizinhos em FULL: o R1 (1.1.1.1), como BDR, e o R3 (3.3.3.3), como DR.
- Nota sobre DR/BDR: os links entre os roteadores são Ethernet, que o OSPF trata como rede broadcast, então cada segmento elege DR e BDR mesmo com apenas dois roteadores. O papel exibido no `show ip ospf neighbor` é o do vizinho. A eleição não é preemptiva (depende de quem subiu primeiro, e depois da prioridade e do maior router-id), então em outra reprodução os papéis podem sair invertidos sem que isso seja um erro.

### Tabela de Rotas (R3)

![show ip route ospf no R3](docs/prints/teste10-r3-show-ip-route-ospf.png)

- Rotas O IA (inter-área) para a sede e para o link do backbone, e a rota padrão O\*E2 aprendida pelo OSPF.

### Traduções NAT/PAT (R2)

![show ip nat translations no R2](docs/prints/teste11-r2-show-ip-nat-translations.png)

- Um host interno (192.168.10.10) saindo pelo IP público 203.0.113.1, com uma porta diferente por conversa.

### Isolamento dos Visitantes (ACL)

![Pings bloqueados no PC-VISITANTES](docs/prints/teste05-06-07-ping-visitantes-bloqueado.png)

![show access-lists no R1 (estado base)](docs/prints/teste12-r1-show-access-lists.png)

- Os três destinos internos bloqueados (VLAN 10, VLAN 20 e filial), com Destination host unreachable vindo do próprio R1 (192.168.10.97).
- Contadores de matches em todas as linhas deny, que provam que foi a ACL quem decidiu. Este print é do estado base (3 regras deny).

### ACL final, SSH e Port Security (hardening)

![ACL final no R1](docs/prints/seg01-r1-show-access-lists.png)

- Estado final da ACL, com as linhas 35 a 37 (links entre roteadores e ISP) acumulando matches. A captura é posterior aos testes de SSH, por isso a ACL VTY-ADMIN já aparece com matches, e as linhas 10 a 30 aparecem sem contagem porque os contadores foram reiniciados antes desta captura.

![SSH do PC-ADMIN para o R1](docs/prints/seg02-ssh-admin-r1.png)

- Login SSH com o banner de aviso, entrando em modo usuário (R1>).

![Violação de port security na Fa0/3 do SW1](docs/prints/seg03-sw1-fa0-3-violacao.png)

- Um MAC diferente do aprendido (…A86F contra o sticky …A86E) entra na porta: ela vai para Secure-shutdown com 1 violação registrada.

### Matriz de Testes Finais (base)

Os testes 1 a 12 foram executados no estado base, antes do hardening. A regressão depois do hardening está no teste 25.

| #  | Teste                                           | Resultado Esperado                            | Resultado Obtido                                                             | Evidência                                                        |
|----|-------------------------------------------------|-----------------------------------------------|------------------------------------------------------------------------------|------------------------------------------------------------------|
| 1  | PC-ADMIN: `ping 192.168.10.74` (PC-TI)          | Sucesso                                       | 4 de 4 respostas, TTL 127                                                    | [print](docs/prints/teste01-02-03-ping-admin.png)                |
| 2  | PC-ADMIN: `ping 192.168.20.10` (PC-FILIAL)      | Sucesso, via OSPF                             | 4 de 4 respostas, TTL 125                                                    | [print](docs/prints/teste01-02-03-ping-admin.png)                |
| 3  | PC-ADMIN: `ping 198.51.100.1` (internet)        | Sucesso, via NAT                              | 4 de 4 respostas, TTL 253                                                    | [print](docs/prints/teste01-02-03-ping-admin.png)                |
| 4  | PC-VISITANTES: `ping 198.51.100.1` (internet)   | Sucesso                                       | 4 de 4 respostas, TTL 253                                                    | [print](docs/prints/teste04-ping-visitantes-internet.png)        |
| 5  | PC-VISITANTES: `ping 192.168.10.10` (PC-ADMIN)  | Bloqueado pela ACL                            | 0 de 4, *Destination host unreachable*                                       | [print](docs/prints/teste05-06-07-ping-visitantes-bloqueado.png) |
| 6  | PC-VISITANTES: `ping 192.168.10.74` (PC-TI)     | Bloqueado pela ACL                            | 0 de 4, *Destination host unreachable*                                       | [print](docs/prints/teste05-06-07-ping-visitantes-bloqueado.png) |
| 7  | PC-VISITANTES: `ping 192.168.20.10` (PC-FILIAL) | Bloqueado pela ACL                            | 0 de 4, *Destination host unreachable*                                       | [print](docs/prints/teste05-06-07-ping-visitantes-bloqueado.png) |
| 8  | PC-ADMIN: `ping 192.168.10.100` (PC-VISITANTES) | Falha, porque a resposta é bloqueada pela ACL | 0 de 4, *Request timed out*                                                  | [print](docs/prints/teste08-ping-admin-visitantes-falha.png)     |
| 9  | R2: `show ip ospf neighbor`                     | 2 vizinhos em FULL                            | 1.1.1.1 em FULL/BDR e 3.3.3.3 em FULL/DR                                     | [print](docs/prints/teste09-r2-show-ip-ospf-neighbor.png)        |
| 10 | R3: `show ip route ospf`                        | Rotas O IA e rota padrão O\*E2                | O IA para 10.0.0.0 e 192.168.10.0, .64 e .96, e O\*E2 0.0.0.0/0 via 10.0.0.5 | [print](docs/prints/teste10-r3-show-ip-route-ospf.png)           |
| 11 | R2: `show ip nat translations`                  | Traduções para 203.0.113.1                    | 4 traduções ICMP de 192.168.10.10 para 203.0.113.1                           | [print](docs/prints/teste11-r2-show-ip-nat-translations.png)     |
| 12 | R1: `show access-lists`                         | Contadores nas linhas deny                    | deny com 18, 8 e 8 matches, permit com 16                                    | [print](docs/prints/teste12-r1-show-access-lists.png)            |

- TTL como prova do caminho: os PCs do Packet Tracer começam com TTL 128 e cada roteador subtrai 1. O TTL 125 do teste 2 é o da resposta do PC-FILIAL, que passa por R3, R2 e R1 na volta. No teste 3 o TTL 253 também é o da resposta: ela sai do ISP com 255 e passa por R2 e R1.

### Matriz de Testes de Hardening

| #  | Teste                                                | Resultado Esperado                    | Resultado Obtido                                                              | Evidência                                                                                                                   |
|----|------------------------------------------------------|---------------------------------------|-------------------------------------------------------------------------------|-----------------------------------------------------------------------------------------------------------------------------|
| 13 | PC-VISITANTES: ping para 10.0.0.2 e 10.0.0.6         | Bloqueado (antes da regra: alcançava) | Antes: 4 de 4 (TTL 254 e 253). Depois: 0 de 4, *Destination host unreachable* | [antes](docs/prints/seg01-ping-visitantes-links-antes.png), [depois](docs/prints/seg01-ping-visitantes-links-bloqueado.png) |
| 14 | PC-VISITANTES: `ping 203.0.113.1` (R2, lado externo) | Bloqueado                             | 0 de 4, *Destination host unreachable*                                        | [print](docs/prints/seg01-ping-visitantes-r2-externo-bloqueado.png)                                                         |
| 15 | PC-VISITANTES: `ping 198.51.100.1` (internet)        | Continua liberado                     | 4 de 4 respostas, TTL 253                                                     | [print](docs/prints/seg01-ping-visitantes-r2-externo-bloqueado.png)                                                         |
| 16 | R1: `show access-lists`                              | Linhas 35 a 37 com matches            | 4 matches em cada uma, permit com 21                                          | [print](docs/prints/seg01-r1-show-access-lists.png)                                                                         |
| 17 | PC-ADMIN: `ssh -l admin 192.168.10.1`                | Acesso ao R1                          | Banner e prompt `R1>`                                                         | [print](docs/prints/seg02-ssh-admin-r1.png)                                                                                 |
| 18 | PC-ADMIN: `ssh -l admin` para 10.0.0.2 e 10.0.0.6    | Acesso ao R2 e ao R3                  | Banner e prompts `R2>` e `R3>`                                                | [print](docs/prints/seg02-ssh-admin-r2-e-r3.png)                                                                            |
| 19 | PC-VISITANTES: `ssh -l admin 192.168.10.97`          | Recusado pela ACL das VTYs            | *% Connection refused by remote host*                                         | [print](docs/prints/seg02-ssh-visitantes-recusado.png)                                                                      |
| 20 | PC-ADMIN: `telnet 192.168.10.1`                      | Sem acesso                            | Conexão aberta e encerrada na hora pelo roteador, sem prompt de login         | [print](docs/prints/seg02-telnet-encerrado.png)                                                                             |
| 21 | R1: `show ip ssh`                                    | SSH v2 ativo                          | *SSH Enabled - version 2.0*, timeout de 120 s e 3 tentativas                  | [print](docs/prints/seg02-r1-show-ip-ssh.png)                                                                               |
| 22 | SW1: MAC diferente na Fa0/3                          | Porta em err-disable                  | `Secure-shutdown`, 1 violação, MAC …A86F contra sticky …A86E                  | [violação](docs/prints/seg03-sw1-fa0-3-violacao.png), [err-disabled](docs/prints/seg03-sw1-fa0-3-err-disabled.png)          |
| 23 | SW1: recuperação da Fa0/3                            | Porta volta a operar                  | `Secure-up` com o MAC original (…A86E) e contador de violações zerado         | [print](docs/prints/seg03-sw1-fa0-3-recuperacao.png)                                                                        |
| 24 | SW2: `show port-security`                            | Sticky aprendido na Fa0/1             | Fa0/1 com máximo 1, 1 MAC (000A.4179.8A60), 0 violações, ação Shutdown        | [print](docs/prints/seg03-sw2-show-port-security.png)                                                                       |
| 25 | PC-ADMIN: pings para PC-TI, PC-FILIAL e internet     | Regressão: tudo continua funcionando  | 4 de 4 respostas nos três destinos (TTL 127, 125 e 253)                       | [print](docs/prints/seg03-ping-regressao.png)                                                                               |

<details>
<summary>Registro completo por etapa (prints)</summary>

| Etapa | O que foi feito              | Evidências |
|-------|------------------------------|------------|
| 3     | VLANs e trunk no SW1         | [show vlan brief](docs/prints/etapa3-sw1-show-vlan-brief.png), [show interfaces trunk](docs/prints/etapa3-sw1-show-interfaces-trunk.png) |
| 4     | Roteamento entre VLANs no R1 | [show ip interface brief](docs/prints/etapa4-r1-show-ip-interface-brief.png), [ping ADMIN](docs/prints/etapa4-ping-admin-gateway-e-ti.png), [ping VISITANTES (antes da ACL)](docs/prints/etapa4-ping-visit-gateway-e-admin-antes-acl.png) |
| 5     | Interfaces de R2, R3 e ISP   | [R1](docs/prints/etapa5-r1-show-ip-interface-brief.png), [R2](docs/prints/etapa5-r2-show-ip-interface-brief.png), [R3](docs/prints/etapa5-r3-show-ip-interface-brief.png), [ISP](docs/prints/etapa5-isp-show-ip-interface-brief.png), [ping R1 para R2](docs/prints/etapa5-ping-r1-para-r2.png), [ping R2 para R3 e ISP](docs/prints/etapa5-ping-r2-para-r3-e-isp.png), [ping PC-FILIAL](docs/prints/etapa5-ping-pc-filial-gateway.png), [falha antes do OSPF](docs/prints/etapa5-ping-admin-filial-falha.png) |
| 6     | OSPF multiárea               | [vizinhos no R2](docs/prints/etapa6-r2-show-ip-ospf-neighbor.png), [rotas no R1](docs/prints/etapa6-r1-show-ip-route-ospf.png), [rotas no R3](docs/prints/etapa6-r3-show-ip-route-ospf.png), [ping](docs/prints/etapa6-ping-admin-filial.png), [tracert](docs/prints/etapa6-tracert-admin-filial.png) |
| 7     | Rota padrão e NAT/PAT        | [rotas no R1](docs/prints/etapa7-r1-show-ip-route.png), [ping com NAT](docs/prints/etapa7-ping-admin-internet.png), [traduções no R2](docs/prints/etapa7-r2-show-ip-nat-translations.png), [ping sem NAT](docs/prints/etapa7-ping-admin-internet-sem-nat-falha.png) |
| 8     | ACL dos visitantes           | [ACL na interface](docs/prints/etapa8-r1-show-ip-interface-g0-0-30.png), [pings bloqueados](docs/prints/etapa8-ping-visitantes-bloqueado.png), [internet e gateway](docs/prints/etapa8-ping-visitantes-internet-e-gateway.png), [contadores](docs/prints/etapa8-r1-show-access-lists.png) |

- Na Etapa 4, a g0/1 do R1 aparece em up/down porque o R2 ainda não estava configurado. Na Etapa 5 ela passa a up/up.
- O print `etapa5-ping-admin-filial-falha` é o "antes" do OSPF e o `etapa6-ping-admin-filial` é o "depois".
- O print `etapa7-ping-admin-internet-sem-nat-falha` registra o experimento de remover o NAT: sem a tradução, o ISP não sabe responder às redes internas.
- O print `etapa4-ping-visit-gateway-e-admin-antes-acl` é o "antes" da ACL: o visitante ainda alcançava o PC-ADMIN.
- Os prints seg01, seg02 e seg03 estão listados nas linhas 13 a 25 da matriz de testes de hardening.

</details>

---

## Problemas Encontrados e Soluções

### VLANs ausentes no running-config do SW1

- Sintoma: o sw1.txt exportado com show running-config não continha as VLANs 10, 20 e 30.
- Causa: o switch guarda a lista de VLANs no arquivo vlan.dat, fora do running-config.
- Solução: incluí os comandos vlan no corpo do configs/sw1.txt, antes das interfaces, para que quem reproduzir o laboratório já as crie junto com o restante.
- Aprendizado: o running-config não é a configuração inteira do equipamento. Para as VLANs, a fonte é o show vlan brief.
- Validação: show vlan brief com ADMIN, TI e VISITANTES nas portas certas.

### Gig0/1 do SW1 listada na VLAN 1

- Sintoma: no show vlan brief, a Gig0/1 aparecia entre as portas da VLAN 1, mesmo com o trunk configurado.
- Causa: o trunk estava configurado (Administrative Mode: trunk), mas o R1 ainda estava desligado, então o link não estava ativo (Operational Mode: down). Enquanto o trunk não sobe, o switch lista a porta junto com as da VLAN 1.
- Solução: confirmei a configuração com show interfaces g0/1 switchport e refiz o show vlan brief depois que o R1 subiu.
- Aprendizado: modo administrativo (o que foi configurado) é diferente de modo operacional (o que está funcionando).
- Validação: show interfaces trunk com a Gig0/1 em trunking e as VLANs 10, 20 e 30 permitidas.

### Nomes inconsistentes (VISITANTE x VISITANTES, PC-VISIT x PC-VISITANTES)

- Sintoma: a VLAN 30 saiu com o nome VISITANTE, e a descrição da porta Fa0/3 dizia PC-VISIT, enquanto o PC se chamava PC-VISITANTES.
- Causa: erro de digitação e nomes diferentes entre o roteiro inicial e a topologia.
- Solução: corrigi o nome da VLAN 30 (name VISITANTES), ajustei a descrição da porta e padronizei o nome do PC em toda a documentação.
- Aprendizado: padronizar os nomes antes de gerar configs e prints evita retrabalho, porque as evidências precisam bater com a documentação.

### show ip nat translations vazio

- Sintoma: ao conferir o NAT no R2, a tabela de traduções vinha vazia.
- Causa: as traduções dinâmicas expiram depois de alguns segundos sem tráfego.
- Solução: rodar o ping e executar o show ip nat translations logo em seguida.
- Validação: quatro traduções ICMP de 192.168.10.10 para 203.0.113.1, com portas diferentes.

### Perda do progresso no Packet Tracer

- Sintoma: a bateria do notebook acabou com o arquivo sem salvar, e as Etapas 1 a 4 foram perdidas.
- Causa: salvei o arquivo só ao fim das etapas, e não a cada poucos comandos.
- Solução: refiz a configuração e conferi equipamento por equipamento (hostname, VLANs, trunk, interfaces e pings) antes de seguir.
- Aprendizado: salvar com Ctrl+S com frequência e exportar o show running-config de cada equipamento serve de backup e também de entregável do projeto.

### Primeiro ping com timeout (ARP)

O primeiro ping de uma sequência costuma dar Request timed out, porque o PC ainda está resolvendo o endereço físico do gateway por ARP. É um comportamento esperado: basta repetir o ping.

### Destination host unreachable: falta de rota ou ACL?

A mesma mensagem, vinda do R1, apareceu em dois cenários. Antes do OSPF, o R1 não conhecia a rede da filial (falta de rota). Depois da ACL, ele passou a barrar os visitantes (bloqueio). Para diferenciar, basta olhar show ip route (a rota existe?) e show access-lists (os contadores subiram?).

---

## Limitações Conhecidas e Decisões Intencionais

- ISP sem hardening e sem rotas internas: ele só simula a internet. Não conhecer as redes internas é justamente o que torna o NAT necessário (experimento da Etapa 7).
- ACL stateless: o permit ip any any final libera todo o resto para os visitantes. Restringir a DNS e web é um próximo passo.
- SSH em modo usuário: o login cai em R1>, e é preciso enable para configurar, porque o usuário admin não tem privilege 15.
- Switches sem gerenciamento remoto: as VTYs estão fechadas e o acesso é só pela console. Gerenciar por SSH exigiria uma VLAN e um IP de gerência.
- Telnet no Packet Tracer: a tentativa abre a conexão TCP e o roteador a encerra na hora, sem prompt de login. O efeito prático é o mesmo de uma recusa.

---

## Estrutura do Repositório

```text
lab-vlan-ospf-nat-packet-tracer/
├── README.md
├── lab-vlan-ospf-nat.pkt
├── configs/
│   ├── r1.txt
│   ├── r2.txt
│   ├── r3.txt
│   ├── isp.txt
│   ├── sw1.txt
│   └── sw2.txt
└── docs/
    ├── topologia.png
    └── prints/
```

---

## Como Executar

1. Clone o repositório:

   ```bash
   git clone https://github.com/Willy-Alves/lab-vlan-ospf-nat-packet-tracer.git
   cd lab-vlan-ospf-nat-packet-tracer
   ```

2. Abra o laboratório no Packet Tracer: carregue o arquivo `lab-vlan-ospf-nat.pkt` (já configurado), ou monte a topologia do zero com os dispositivos e as conexões descritos acima e configure o IP, a máscara e o gateway dos 4 PCs.

3. Para reproduzir do zero, aplique as configurações de `configs/` em cada equipamento: abra a aba CLI, responda `no` ao diálogo inicial (nos roteadores), aperte Enter e cole o conteúdo do arquivo correspondente. Aplique primeiro os switches (`sw1.txt` e `sw2.txt`) e depois os roteadores. Os arquivos partem do `show running-config` do estado final, com os ajustes necessários para serem reaplicados: sem prompt nem cabeçalho, com `no shutdown` explícito nas interfaces em uso, banner com delimitador `#`, ACL com números de linha explícitos, chave RSA no final e sem MACs sticky fixos.

4. Nos roteadores R1, R2 e R3, o arquivo termina com `crypto key generate rsa general-keys modulus 1024`. A geração leva alguns segundos, e linhas coladas durante esse tempo podem ser perdidas. Confirme com `show crypto key mypubkey rsa` e, se faltar algo, cole o restante de novo. Se a sua versão do Packet Tracer não aceitar essa sintaxe, use `crypto key generate rsa` e informe `1024` quando ele perguntar o tamanho do módulo.

5. O port security usa MAC sticky: os switches aprendem o MAC dos seus PCs no primeiro quadro que receberem, então configure o IP dos PCs e faça um ping antes de conferir o `show port-security`. Se trocar um PC de porta, ela entra em err-disable. Para recuperar: `shutdown` e `no shutdown` na interface, ou `clear port-security sticky interface fa0/1` para esquecer o MAC antigo.

6. Valide cada camada:

   ```text
   show vlan brief
   show interfaces trunk
   show ip ospf neighbor
   show ip route
   show ip nat translations
   show access-lists
   show ip ssh
   show port-security
   ```

   Depois execute os pings das matrizes de testes.

---

## Próximos Passos

> Estas são ideias que pretendo implementar aos poucos, para me desafiar e ver até onde consigo chegar. Além de um projeto de portfólio, vejo este laboratório como parte do meu aprendizado, e fico aberto a correções e sugestões (pode abrir uma issue).

- Restringir os visitantes a DNS e web (em vez do permit ip any any), seguindo o princípio do menor privilégio.
- Adicionar DHCP nos roteadores para atribuir IPs automaticamente, e depois DHCP snooping nos switches.
- Criar uma VLAN de gerência e habilitar SSH nos switches.
- Autenticar o OSPF (MD5) entre os roteadores.
- Trocar a VLAN nativa do trunk e desabilitar a negociação de trunk (DTP) nas portas de uplink.

---

## Autor

Willy Alves Silva · [GitHub](https://github.com/Willy-Alves)
