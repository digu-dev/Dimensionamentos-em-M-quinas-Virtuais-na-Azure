# 🚀 Configurando Recursos e Dimensionamentos em VMs na Azure

Este repositório contém o resumo técnico e as lições aprendidas durante o laboratório prático da **DIO**, focado no provisionamento e otimização de Máquinas Virtuais na plataforma Microsoft Azure.

## 📝 Resumo do Aprendizado

Durante o desenvolvimento deste lab, explorei os conceitos fundamentais de **IaaS**, compreendendo como a escolha dos recursos impacta diretamente na performance e no custo de uma solução em nuvem.

### 1. Escolha e Dimensionamento de VM
Aprendi que o dimensionamento (Sizing) não é apenas sobre escolher a máquina mais potente, mas sim a mais adequada à carga de trabalho:
* **Séries de VM:** Compreendi a diferença entre instâncias de uso geral (Série D), computação intensiva (Série F) e as instâncias econômicas (Série B - Burstable), ideais para ambientes de desenvolvimento como os que criei (`MyLowCostVM`).
* **Região:** A importância de escolher a região correta para minimizar a latência e otimizar custos.



### 2. Armazenamento e Discos
O desempenho de entrada e saída (IOPS) depende do tipo de disco selecionado:
* **Standard HDD:** Baixo custo, para cargas de trabalho pouco frequentes.
* **Standard SSD / Premium SSD:** Para aplicações que exigem baixa latência e alta disponibilidade.

### 3. Redes e Segurança
Configurei componentes essenciais para a conectividade da VM:
* **VNet e Subnets:** Isolamento da rede privada.
* **IP Público:** Necessário para acesso via SSH ou RDP.
* **NSG (Network Security Group):** Criação de regras de entrada para permitir apenas o tráfego necessário (Porta 22), seguindo o princípio do privilégio mínimo.



### 4. Alta Disponibilidade e Escalabilidade
Explorei conceitos como:
* **Conjuntos de Disponibilidade (Availability Sets):** Proteção contra falhas de hardware e atualizações.
* **Escalabilidade Vertical vs. Horizontal:** Entendi quando aumentar o poder da máquina existente ou quando adicionar mais máquinas ao conjunto.

---

## 💡 Insights e Melhores Práticas
- **Automação de Desligamento:** Uma das melhores formas de economizar em laboratórios é configurar o auto-shutdown para evitar gastos desnecessários fora do horário de estudo.
- **Tagging:** Utilizar tags (ex: `Ambiente: Dev`, `Projeto: Estudo-DIO`) ajuda imensamente na organização e na leitura das faturas de custo.
- **Monitoramento:** O uso do *Azure Monitor* e *Metrics* permite identificar se a VM está superdimensionada ou subdimensionada.

---

## 📁 Evidências do Laboratório
As imagens da implantação bem-sucedida dos recursos (VM, VNet e SQL Server) estão organizadas na pasta `/images` deste repositório, demonstrando o status "Created" e "Accepted" de cada serviço.

<img width="1919" height="908" alt="Captura de tela 2026-04-03 143753" src="https://github.com/user-attachments/assets/65911dd5-e44f-41b9-b581-1eb5e7dd2501" />


---
*Este resumo faz parte do meu portfólio de estudos em Cloud Computing e Sistemas de Informação.*

**Conecte-se comigo:**
[Seu LinkedIn/Link aqui]
