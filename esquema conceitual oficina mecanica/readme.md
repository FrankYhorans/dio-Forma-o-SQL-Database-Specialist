Sistema de Controle de Ordens de Serviço - Oficina Mecânica
Este repositório contém o Esquema Conceitual de um banco de dados projetado para gerenciar o fluxo operacional de uma oficina mecânica, desde a entrada do veículo até a conclusão da ordem de serviço (OS).

📌 Objetivo do Projeto
O objetivo é automatizar e organizar o controle de execuções de serviços, garantindo que cada etapa (identificação do problema, designação de equipe, cálculo de custos e autorização do cliente) seja devidamente registrada e rastreável.

🛠️ O Contexto (Narrativa)
O sistema foi modelado com base nas seguintes premissas de negócio:

Clientes e Veículos: Clientes possuem veículos que são levados para consertos ou revisões.

Equipes de Trabalho: Cada veículo é atendido por uma equipe de mecânicos.

Ordem de Serviço (OS): Documento central que registra data de emissão, valor total, status e data prevista de entrega.

Composição de Custos:

Mão de obra: Calculada com base em uma tabela de referência.

Peças: Valor unitário somado ao subtotal da OS.

Aprovação: A execução só inicia após a autorização expressa do cliente.

📐 Esquema Conceitual
O modelo foca na clareza das relações entre as entidades principais:

Cliente: (CPF, Nome, Telefone, Endereço).

Veículo: (Placa, Modelo, Marca, Ano).

Equipe: Agrupamento de mecânicos para execução de tarefas específicas.

Mecânico: (Código, Nome, Endereço, Especialidade).

Ordem de Serviço (OS): O hub de informações financeiras e temporais.

Serviço & Peças: Entidades que detalham os itens de custo da OS.

[!TIP] Destaque do Especialista: Note a relação N:N (Muitos para Muitos) entre Mecânicos e Equipes, ou entre OS e Serviços, que foi resolvida com entidades associativas para garantir a integridade referencial.

🚀 Como Visualizar
O esquema conceitual foi gerado utilizando ferramentas de modelagem de dados de alto nível. Você pode conferir o diagrama na pasta /img ou visualizá-lo abaixo:

🗂️ Estrutura do Repositório
/img: Exportação do diagrama em alta resolução (PNG/SVG).

README.md: Documentação principal do projeto.

✒️ Autor
Desenvolvido por FRANK YHORANS como parte do desafio de modelagem de dados.