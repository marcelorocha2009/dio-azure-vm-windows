# dio-azure-vm-windows
Desafio de Projeto DIO - Criação e Configuração de Máquina Virtual Windows no Microsoft Azure
# ☁️ Criação e Configuração de Máquina Virtual no Microsoft Azure

Este repositório apresenta a documentação técnica e as evidências práticas do desafio de projeto sobre computação em nuvem, realizado através do provisionamento, configuração e gerenciamento de uma **Máquina Virtual (VM) Windows no Portal do Azure**.

---

## 🎯 Objetivos do Projeto

- Compreender os conceitos de **IaaS (Infraestrutura como Serviço)** no Microsoft Azure.
- Provisionar um **Grupo de Recursos** e uma **Máquina Virtual Windows** utilizando a assinatura **Azure for Students**.
- Configurar regras de rede, acesso remoto seguro (**RDP**) e políticas de região permitidas.
- Aplicar boas práticas de **FinOps e gestão de custos** na nuvem.

---

## ⚙️ Especificações da Infraestrutura Provisionada

- **Assinatura:** Azure for Students
- **Grupo de Recursos:** `rg-vm-dio`
- **Nome da Máquina Virtual:** `vm-windows-dio`
- **Região:** West US 3 (definida conforme política de locais permitidos da assinatura)
- **Sistema Operacional:** Windows Server 2022 Datacenter: Azure Edition (x64 Gen2)
- **Tamanho da Instância:** `Standard D2as v4` (2 vCPUs, 8 GiB de memória RAM)
- **Rede Virtual / Sub-rede:** `vm-windows-dio-vnet` / `default` (`10.0.0.0/24`)
- **Porta de Entrada Liberada:** `RDP (3389)`

---

## 🛠️ Passo a Passo da Implementação

### 1. Diagnóstico de Políticas e Regiões Permitidas
Durante o planejamento da implantação na assinatura acadêmica, foi identificada uma política de restrição geográfica (`RequestDisallowedByAzure`). Utilizando o **Azure Resource Graph Explorer**, foram consultadas as atribuições de política (*Allowed resource deployment regions*) para selecionar uma região homologada (`West US 3`).

### 2. Configuração Básica, Discos e Rede
- Criação do grupo de recursos isolado `rg-vm-dio`.
- Configuração do disco do sistema operacional com exclusão vinculada à VM.
- Provisionamento automático da Rede Virtual (`vm-windows-dio-vnet`), interface de rede e IP público, configurados para exclusão automática junto com a máquina virtual.
- Liberação da porta `3389 (RDP)` no Grupo de Segurança de Rede (NSG) para acesso remoto.

### 3. Implantação e Validação
Após a aprovação na etapa de revisão, o *deploy* foi concluído com sucesso no Portal do Azure.

![Implantação Concluída](images/02-implantacao-concluida.png.jpg)

### 4. Máquina Virtual em Execução
Visão geral da instância `vm-windows-dio` ativa e pronta para conexão via Área de Trabalho Remota (RDP):

![Visão Geral da VM](images/vm-windows-dio.jpg)

---

## 💰 Boas Práticas e Gerenciamento de Custos (FinOps)

Para otimizar o uso dos créditos da assinatura **Azure for Students** e evitar cobranças residuais:
- **Exclusão vinculada de recursos:** disco do SO, interface de rede (NIC) e endereço IP público configurados para serem excluídos automaticamente junto com a VM.
- **Desligamento automático (*Auto-shutdown*):** configurado para interromper a cobrança por hora de computação fora do horário de testes.
- **Limpeza do ambiente:** exclusão completa do Grupo de Recursos `rg-vm-dio` após a conclusão dos testes e captura das evidências.

---

## 🏆 Conquistas e Estudos Complementares

Conclusão do módulo oficial **Introdução às máquinas virtuais do Azure** na plataforma Microsoft Learn:

![Conquista Microsoft Learn](images/conquista-microsoft-learn.png.png)

---

## 📁 Estrutura do Repositório

```text
├── images/
│   ├── 02-implantacao-concluida.png.jpg
│   ├── vm-windows-dio.jpg
│   └── conquista-microsoft-learn.png.png
└── README.md
```

---

## 📚 Referências

- [Início Rápido: Criar uma máquina virtual do Windows no Portal do Azure (Microsoft Learn)](https://microsoft.com)
- [Documentação Oficial do GitHub](https://github.com)
- [Guia de Sintaxe Markdown](https://github.com)
