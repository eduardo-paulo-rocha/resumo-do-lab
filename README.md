# Visão Geral do Portal Microsoft Azure e Localização de Serviços (AZ-900)

## 🎯 Propósito do Documento

Este documento resume a exploração inicial do portal Microsoft Azure, focando na personalização da interface, na navegação e na localização de serviços por categoria, servindo como base para os fundamentos da certificação AZ-900.

---

## 🚀 Acesso e Visuais do Portal

### Criação da Conta e Pré-requisitos
Para acompanhar o conteúdo, é fundamental ter criado a conta na plataforma Azure, obtido os créditos e entendido os serviços gratuitos, conforme explicado no vídeo introdutório.

### Uniformidade do Portal
O portal do Microsoft Azure é visualmente o mesmo para todos os usuários, seja para contas de grandes empresas ou para contas de teste (trial). O menu e a interface são idênticos.

### Limitações da Conta Trial
Embora o visual seja o mesmo, contas trial (gratuitas) podem ter restrições na criação de certos tipos de recursos que são muito caros ou na disponibilidade de serviços em determinadas regiões. Isso é uma questão de disponibilidade do serviço, e não um problema do usuário.

---

## ⚙️ Personalização da Interface

É possível personalizar a experiência no portal Azure através de configurações acessíveis no canto superior direito após o login.

### Idioma e Região
O idioma e a região podem ser alterados na chavezinha (configurações), permitindo que o usuário escolha o idioma que faça mais sentido (o falante do áudio, por exemplo, alterou de inglês para português para a aula).

### Aparência
As configurações de aparência e exibição de inicialização também são ajustáveis. É possível trocar o modo de exibição do menu (encaixado ou tela inteira) e alterar o tema de cores, como mudar o padrão azul para uma barra preta.

---

## 🔍 Localizando Serviços por Categoria

O painel principal oferece um botão chamado **"Todos os serviços"**, que organiza todos os recursos disponíveis no Azure por categorias.

### Categorias de Serviços
As categorias são diversas e incluem:
*   Inteligência artificial.
*   Machine learning.
*   Análise.
*   Computação.
*   Contêiners.
*   Banco de dados.
*   DevOps.
*   Híbrido.
*   Multi-nuvem.
*   E muitas outras.

### Exemplos de Serviços por Categoria

#### 💻 Computação (Computing)
Nesta categoria, encontram-se serviços como:
*   Área de trabalho virtual do Azure.
*   Chaves SSH.
*   Conjunto de disponibilidade.
*   Contas de laboratório.
*   Imagens.
*   Máquinas virtuais.
*   Discos.
*   Serviços categorizados como Plataforma como Serviço (PaaS).

#### 🌐 Redes (Networking)
Esta seção é fundamental para criar redes seguras, lembrando que a nuvem é um ambiente virtualizado. Exemplos incluem:
*   **Azure Bastion:** Funciona como um *jump server* (servidor ponte) para acesso seguro às máquinas na rede.
*   Endereço de IP.
*   Gateway.
*   Links.
*   Zona de DNS.
*   Express Route.
*   Emparelhamento de rede (*peering*).
*   Load Balance.

É crucial criar *firewalls* e cuidar da segurança, pois o fato de estar na nuvem não significa que o ambiente está automaticamente seguro.

#### 💾 Armazenamento (Storage)
Esta categoria inclui serviços relacionados a:
*   Servidores.
*   Discos.
*   Migração: Existem estratégias para carregar grandes volumes de dados (terabytes) para a nuvem sem depender apenas da internet, o que é um ponto muito importante para empresas.

---

## ⚠️ Alerta Crítico: Versão Prévia (Preview) e Garantia

### Versão Prévia
Serviços que aparecem como **"versão prévia"** (preview) estão começando a ser disponibilizados e estão em fase de teste e avaliação.

### Falta de SLA (Garantia)
Todo produto em versão prévia não possui um **Acordo de Nível de Serviço (SLA)**, que é a garantia de que o serviço irá continuar. Existe a possibilidade de a Microsoft retirar o produto se ele não for aprovado.

### Risco de Produção
Colocar um serviço em versão prévia em produção é altamente caótico e feito por conta e risco do usuário, pois em caso de falha ou retirada do serviço, não é possível reclamar com a Microsoft, já que o produto não possui garantia (SLA).

---

## 📚 Conclusão

A computação em nuvem é considerada o presente para todas as profissões de TI (Desenvolvedor, IA, Banco de dados, etc.). É essencial que profissionais de TI criem suas contas gratuitas para acompanhar os laboratórios e se capacitarem para a certificação AZ-900.