 <div align="center">

# 🏢 Trionetix Solutions

**Infraestrutura de Redes Corporativas | Matriz e Filial**

<img src="https://img.shields.io/badge/Cisco-Networking-049FD9?style=for-the-badge&logo=cisco&logoColor=white" alt="Cisco">
<img src="https://img.shields.io/badge/Fortinet-FortiGate-EE3124?style=for-the-badge&logo=fortinet&logoColor=white" alt="Fortinet">
<img src="https://img.shields.io/badge/Windows%20Server-0078D4?style=for-the-badge&logo=windows&logoColor=white" alt="Windows Server">
<img src="https://img.shields.io/badge/Linux-FCC624?style=for-the-badge&logo=linux&logoColor=black" alt="Linux">
<img src="https://img.shields.io/badge/Zabbix-DC382D?style=for-the-badge&logo=zabbix&logoColor=white" alt="Zabbix">
<img src="https://img.shields.io/badge/Grafana-F46800?style=for-the-badge&logo=grafana&logoColor=white" alt="Grafana">

</div>

---

## 📌 Sobre o projeto

O **Trionetix Solutions** consiste no desenvolvimento de uma infraestrutura de redes corporativas para uma empresa de pequeno porte, composta por uma unidade matriz e uma filial, interligadas por meio de uma VPN IPsec Site-to-Site.

A solução contempla a implementação e organização dos ambientes de rede, segmentação por VLANs, configuração de equipamentos de infraestrutura, políticas de segurança e serviços essenciais para o funcionamento de um ambiente corporativo.

A arquitetura também integra serviços de Active Directory, banco de dados e monitoramento de infraestrutura, buscando proporcionar uma estrutura organizada, segura, gerenciável e preparada para futuras expansões.

## 🎯 Objetivos

- Projetar e implementar uma infraestrutura de rede corporativa com matriz e filial.
- Segmentar os ambientes utilizando VLANs.
- Configurar switches e equipamentos de rede.
- Implementar comunicação segura entre as unidades por meio de VPN IPsec Site-to-Site.
- Configurar políticas de firewall e controle de acesso utilizando FortiGate.
- Implementar serviços de diretório com Active Directory.
- Disponibilizar um ambiente dedicado para banco de dados.
- Implementar monitoramento da infraestrutura utilizando Zabbix e Grafana.
- Aplicar conceitos de segurança, disponibilidade e administração de redes corporativas.

## 🏗️ Arquitetura da solução

A infraestrutura é dividida em dois ambientes principais: **Matriz** e **Filial**.

Cada unidade possui sua própria estrutura de rede, com segmentação lógica por VLANs e políticas específicas de comunicação e segurança.

A interligação entre os ambientes é realizada por meio de um túnel VPN IPsec Site-to-Site, permitindo a comunicação entre as redes privadas das duas unidades.

### Diagrama da topologia

<p align="center">
  <img src="./Topologia%20Trionetix.drawio.png" alt="Topologia da infraestrutura corporativa Trionetix Solutions" width="100%">
</p>

<p align="center">
  <em>Topologia da infraestrutura de rede corporativa com matriz e filial.</em>
</p>

### Componentes da infraestrutura

| Componente | Finalidade |
|---|---|
| Switches Cisco | Comutação e segmentação da rede |
| FortiGate | Firewall, políticas de segurança e VPN |
| Active Directory | Gerenciamento centralizado de usuários e recursos |
| Servidor de banco de dados | Armazenamento e gerenciamento de dados |
| Zabbix | Monitoramento da infraestrutura |
| Grafana | Visualização de métricas e dashboards |
| VPN IPsec | Comunicação segura entre matriz e filial |

## 🏢 Unidade Matriz

A matriz concentra os principais serviços corporativos e possui uma estrutura de rede segmentada para separar servidores, colaboradores e equipe de TI.

### Segmentação de rede

| VLAN | Identificação | Rede | Gateway |
|---|---|---|---|
| VLAN 3 | Servidores | `192.168.3.0/24` | `192.168.3.1` |
| VLAN 5 | Colaboradores | `192.168.5.0/24` | `192.168.5.1` |
| VLAN 8 | Equipe de TI | `192.168.8.0/24` | `192.168.8.1` |
| VLAN 999 | VLAN Isolada | — | — |

### Recursos e serviços

- Servidor principal: `192.168.3.10`.
- Active Directory: `192.168.3.20`.
- FortiGate responsável pelo roteamento e controle de tráfego.
- Switch com configuração de portas Access e Trunk.
- Políticas de comunicação entre as VLANs.

## 🏬 Unidade Filial

A filial possui uma infraestrutura independente, organizada para atender aos colaboradores, à equipe de TI e ao ambiente dedicado ao banco de dados.

### Segmentação de rede

| VLAN | Identificação | Rede | Gateway |
|---|---|---|---|
| VLAN 5 | Colaboradores | `10.10.5.0/24` | `10.10.5.1` |
| VLAN 8 | Equipe de TI | `10.10.8.0/24` | `10.10.8.1` |
| VLAN 10 | Banco de Dados | `10.10.10.0/24` | `10.10.10.1` |
| VLAN 999 | VLAN Isolada | — | — |

### Recursos e serviços

- Segmentação de usuários e serviços por VLAN.
- Ambiente dedicado ao banco de dados em servidor Linux.
- FortiGate responsável pelo roteamento e controle de tráfego.
- Switch com configuração de portas Access e Trunk.
- Políticas de comunicação entre as redes.

## 🔐 Segurança e conectividade

A segurança da infraestrutura é centralizada principalmente nos equipamentos FortiGate, responsáveis pelo roteamento entre redes, controle de tráfego e estabelecimento da conexão VPN entre as unidades.

### VPN IPsec Site-to-Site

A conexão VPN IPsec permite a comunicação entre a matriz e a filial por meio de um túnel criptografado, possibilitando a integração dos ambientes e o acesso controlado aos recursos corporativos.

### Políticas de segurança

A comunicação entre as VLANs é controlada por políticas específicas, respeitando a necessidade de acesso de cada ambiente.

**Principais medidas implementadas:**

- Segmentação lógica utilizando VLANs.
- Controle de tráfego por políticas de firewall.
- Comunicação entre matriz e filial por VPN IPsec.
- Restrição de acesso aos servidores e banco de dados.
- Separação dos ambientes de colaboradores e equipe de TI.
- Isolamento de portas de switch não utilizadas por meio da VLAN 999.
- Utilização de autenticação e controle de acesso administrativo.

## 📡 Monitoramento da infraestrutura

O projeto contempla a utilização de ferramentas de monitoramento para acompanhar o funcionamento dos recursos de infraestrutura.

| Ferramenta | Aplicação |
|---|---|
| Zabbix | Monitoramento de disponibilidade e desempenho da infraestrutura |
| Grafana | Visualização de métricas e criação de dashboards |

A integração dessas ferramentas permite acompanhar informações operacionais do ambiente e facilita a identificação de possíveis falhas e comportamentos anormais.

## ⚙️ Configurações de rede

O repositório disponibiliza os arquivos de configuração dos switches utilizados nos ambientes de matriz e filial.

- [📄 Configuração do switch da Matriz](./SW-MATRIZ.txt)
- [📄 Configuração do switch da Filial](./SW-FILIAL.txt)

Os arquivos contemplam configurações de VLANs, portas Access e Trunk, identificação de interfaces e desativação de portas não utilizadas.

## 📚 Documentação do projeto

O documento completo apresenta informações adicionais sobre o planejamento, a arquitetura e a implementação da infraestrutura.

- [📘 Documentação completa — Trionetix Solutions (PDF)](./Trionetix%20Solutions.pdf)
- [🖼️ Diagrama da topologia de rede](./Topologia%20Trionetix.drawio.png)

## 🧠 Conhecimentos aplicados

O desenvolvimento do projeto envolveu a aplicação de conhecimentos relacionados a:

- Infraestrutura de TI e Redes de Computadores.
- Arquitetura de redes corporativas.
- Configuração e administração de switches.
- VLANs e segmentação de redes.
- Roteamento e comunicação entre redes.
- Firewall e políticas de segurança.
- FortiGate e VPN IPsec Site-to-Site.
- Windows Server e Active Directory.
- Linux e administração de servidores.
- Banco de dados.
- Monitoramento com Zabbix e Grafana.
- Segurança da informação.

---

<div align="center">

**Trionetix Solutions | Infraestrutura de Redes Corporativas**

Projeto de Trabalho de Conclusão de Curso (TCC), desenvolvido durante o curso Técnico em Redes de Computadores pelo SENAI.

</div>
