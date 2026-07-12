# 🛒 Sistema de Controle de Estoque e Vendas (Java)

![Java](https://img.shields.io/badge/Java-ED8B00?logo=openjdk&logoColor=white)
![Gradle](https://img.shields.io/badge/Gradle-02303A?logo=gradle&logoColor=white)

Aplicação de **console (CLI)** em **Java** que simula o controle de estoque e
vendas de um armazém. O projeto pratica **Programação Orientada a Objetos (POO)**,
`record`, `BigDecimal` para valores monetários e a **Stream API** para filtros e
ordenação.

---

## ⚙️ Funcionalidades

O sistema exibe um menu interativo no terminal com as operações:

1. **Verificar estoque** de cestas básicas.
2. **Verificar caixa** (saldo em dinheiro).
3. **Receber cestas** (entrada de mercadoria com data de validade e preço).
4. **Vender cestas** (saída de mercadoria, atualizando o caixa).
5. **Remover itens vencidos** (limpeza automática do estoque por validade).
6. **Sair**.

---

## 🧱 Estrutura do código

| Arquivo | Responsabilidade |
| :--- | :--- |
| `Main.java` | Menu interativo e orquestração das operações. |
| `BasicBasket.java` | `record` que representa uma cesta (validade + preço). |
| `box.java` | Lógica auxiliar do domínio. |
| `build.gradle.kts` | Configuração de build com **Gradle** (Kotlin DSL). |

---

## ▶️ Como executar

Pré-requisitos: **JDK 17+** e **Gradle** (ou use o wrapper `./gradlew`).

```bash
git clone https://github.com/Ka1ux/Microsservico_de_Controle_de_E-commerce.git
cd Microsservico_de_Controle_de_E-commerce

# Compilar e rodar
gradle run
```

Ou compile manualmente:

```bash
javac -d out src/main/java/br/com/Ka1ux/*.java
java -cp out br.com.Ka1ux.Main
```

Siga o menu digitando o número da opção desejada.

---

## 🎯 O que dá para aprender aqui
- Modelagem de domínio com **POO** e `record`.
- Uso correto de **`BigDecimal`** para dinheiro (sem erros de ponto flutuante).
- **Stream API** para filtrar, ordenar e agregar coleções.

---

### 👤 Autor
**Kauã Barroso** · [@Ka1ux](https://github.com/Ka1ux)
