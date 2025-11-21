# Bytebank TDD - Sistema Bancário com 100% de Cobertura

Projeto desenvolvido para aplicar a metodologia **TDD (Test Driven Development)** na implementação de regras de negócio bancárias complexas. O foco principal é a garantia de qualidade de software e a confiabilidade do código através de testes automatizados rigorosos.

## 🛠️ Tecnologias e Ferramentas

* **Python 3**: Linguagem base.
* **Pytest**: Framework de testes.
* **Pytest-Cov & Coverage.py**: Ferramentas de análise de cobertura de código.
* **Marcadores Customizados**: Organização de testes via `pytest.ini`.

## 🎯 Habilidades Demonstradas

### 1. Test Driven Development (TDD)
O projeto segue o ciclo *Red-Green-Refactor*. As funcionalidades, como cálculo de bônus e validação de idade, foram implementadas apenas após a criação dos testes correspondentes.

### 2. Qualidade e Cobertura de Código
O projeto mantém **100% de cobertura de testes** (Lines Covered: 33/33), garantindo que todas as ramificações lógicas (branches) e linhas de código sejam validadas.
* A configuração técnica foi refinada no arquivo `.coveragerc` para excluir métodos irrelevantes (como `__str__`) da métrica, focando na lógica de negócio real.

### 3. Boas Práticas de Teste
* **Configuração Centralizada**: Uso do `pytest.ini` para padronizar a execução com flags de verbosidade e relatórios (`addopts = -v --cov=codigo`).
* **Clean Code**: Separação clara entre código de produção (`codigo/`) e suítes de teste (`tests/`).

## 🚀 Como Executar o Projeto

1.  **Clone o repositório:**
    ```bash
    git clone [https://github.com/seu-usuario/bytebank-tdd.git](https://github.com/seu-usuario/bytebank-tdd.git)
    cd bytebank-tdd
    ```

2.  **Instale as dependências:**
    ```bash
    pip install -r requirements.txt
    ```

3.  **Execute os testes:**
    Graças à configuração no `pytest.ini`, basta rodar:
    ```bash
    pytest
    ```
    *Isso executará os testes e gerará automaticamente o relatório de cobertura no terminal.*

## 📊 Relatório de Testes

O projeto está configurado para validar cenários críticos, como:
* ✅ Cálculo correto de bônus (10% do salário).
* ✅ Tratamento de exceções para salários muito altos.
* ✅ Regras de decréscimo salarial para diretoria.
* ✅ Manipulação de datas e
