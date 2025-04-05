##  Planejamento de Projeto

O planejamento de produto e a gestão do backlog são fundamentais para o sucesso de qualquer desenvolvimento de produto, pois garantem que os esforços da equipe estejam alinhados com as necessidades dos usuários e as metas do negócio. O planejamento de produto define a visão, as prioridades e os recursos necessários para criar uma solução eficaz, enquanto o backlog, uma lista organizada de tarefas e funcionalidades a serem implementadas, permite que a equipe se concentre no que realmente é importante e priorize as entregas. Um backlog bem gerido assegura que a equipe trabalhe de maneira eficiente, evitando desperdícios de tempo e recursos, e permite uma adaptação constante às mudanças do mercado ou feedbacks dos usuários, mantendo o produto relevante e competitivo.


###  1.1	Histórias de usuário:

*  a) Como paciente, quero poder visualizar a listagem de hospitais, clinicas e/ou postos de saúde, filtrando pela minha localização, saúde, para poder escolher uma unidade mais próxima de mim.

* b) Como paciente, quero poder visualizar a quantidade de pessoas em um determinado hospital, clinica ou posto de saúde, para verificar a lotação e auxiliar na minha tomada de decisão para definir para qual unidade devo me encaminhar.

* c) como paciente, quero visualizar o tempo de espera atual de uma determinada hospital, clinica ou posto de saúde, para que eu possa decidir em qual unidade devo ir.

* d) como hospital, quero poder cadastrar minha unidade de atendimento no sistema, para que os pacientes possam visualizar a lotação e o tempo de espera.

###  1.2	Critérios de aceitação:

* a)	Dado, que o paciente esta logado no Fila livre, quando ele insere o CEP da sua residência, então a lista de unidades será visível para o paciente baseada na sua geolocalização.
* b)	Dado, que o paciente esteja visualizando a listagem de unidades próximas, quando ele escolher uma unidade especifica, então terá a quantidade aproximada de pacientes aguardando atendimento na unidade.  
* c)	Dado, que o paciente esteja visualizando uma unidade especifica, quando tiver acesso aos detalhes de capacidade, então poderá visualizar o tempo de espera aproximado daquela unidade.

* d)	Dado, que o hospital tenha feito a configuração da aplicação, quando ele cadastrar as informações do hospital no sistema, então a unidade ficará visível aos pacientes da região.
* e)	Dado, que o órgão publico tenha acesso aos dados do sistema, quando ele estiver logado, então poderá garantir que as leis de proteção de dados estejam sendo aplicadas/reforçadas devidamente.

### 1.3 Backlog de Produto:

![image](https://github.com/user-attachments/assets/0290d38a-c0f4-498a-bc9d-741b6d19a14d)

### Riscos (mitigação e contingencia)

![Captura de tela 2025-04-05 093228](https://github.com/user-attachments/assets/c51f9ee9-006b-4d74-8c62-d57ed9d29fb5)

###	Cronograma do Projeto

![Captura de tela 2025-04-05 092536](https://github.com/user-attachments/assets/8bbbf089-cf9e-45e4-a3a9-5cd8374bd1b8)

### Quadro Kanban

![Captura de tela 2025-04-05 092555](https://github.com/user-attachments/assets/d88d2707-1570-4f6e-b971-fd0e204996e1)

***


## Estimativa: Métrica Pontos por Casos de Uso - PUC

| Caso de Uso                           | Tipo de interação | Regras de negócio | Entidades | Tipos de manipulação | Total PNAs | Coeficiente | PA  | DA  | PUC  |
|--------------------------------------|-------------------|-------------------|-----------|----------------------|------------|-------------|-----|-----|------|
| UC1: Inserir dados de geolocalização | 3 | 1                 | 2         | 1                    | 9          | 1           | 9   | 20  | 5    |
| UC2: Informar lotação em tempo real  | 5 | 2                 | 3         | 2                    | 11         | 1           | 11  | 20  | 6.11 |
| UC3: Cadastrar no sistema            | 4 | 3                 | 3         | 3                    | 13         | 1           | 13  | 20  | 7.22 |
| **TOTAL PUC**                        |                   |                   |           |                      |            |             |     |     | **18.33** |

---

## Detalhamento dos Casos de Uso

### UC1: Inserir dados de geolocalização
- **Tipo de interação:** Complexa e média (interação do paciente com interface gráfica)
- **Regras de Negócio:**
  - Paciente deve ter o aplicativo instalado no dispositivo
- **Entidades:** Paciente, Localização
- **Tipo de manipulação:** Fornecimento da localização para busca de hospitais

### UC2: Informar lotação em tempo real
- **Tipo de interação:** Complexa e média (interação entre sistemas via API)
- **Regras de Negócio:**
  - Hospital deve estar cadastrado no sistema
  - Hospital deve ter API funcionando
- **Entidades:** Hospital, Lotação
- **Tipo de manipulação:** Consulta e atualização de dados de lotação

### UC3: Cadastrar no sistema
- **Tipo de interação:** Complexa e média (interação do hospital com interface web)
- **Regras de Negócio:**
  - Hospital deve possuir CNPJ válido
  - Hospital deve ter API compatível
  - Sistema deve validar os dados do hospital
- **Entidades:** Hospital, Sistema
- **Tipo de manipulação:** Criação, validação e ativação do cadastro

---

## Definir Parâmetros

- **DA =** 20
- **Valor Hora =** R$ 50,00
- **Jornada Trabalho =** 6 horas
- **Produtividade PUC =** 15 horas
- **Tamanho Equipe =** 3

---

## Esforço, Prazo e Custo

- **Esforço:**
  \[
  Esforço = PUC * Jornada Trabalho = 18,33 * 6 = 109,98 horas
  \]

- **Prazo:**
  \[
  Prazo = Esforço / (Tamanho Equipe * Jornada Trabalho) = 109,98 / (3 * 6) = 6,11 → 7 dias
  \]

- **Custo:**
  \[
  Custo = Esforço * Valor Hora = 109,98 * 50,00 = R$ 5.499,00
  \]

---