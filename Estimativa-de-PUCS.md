# Estimativa de Pontos por Caso de Uso - Projeto Fila Livre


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