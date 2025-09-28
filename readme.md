# Super Trunfo – Comparação de Cartas com Múltiplos Atributos

## 📖 Descrição

Este projeto implementa em linguagem C uma versão simplificada do jogo **Super Trunfo**, onde duas cartas de países são comparadas com base em diferentes atributos.

O jogador escolhe **dois atributos** para comparar, e o programa calcula automaticamente o vencedor de cada atributo e o vencedor final com base na soma dos valores.

---

## 🚀 Funcionalidades

- Estrutura de dados `struct` para armazenar informações de cada país.
- Menu interativo que permite a escolha de **dois atributos distintos** para a comparação.
- Comparação de atributos entre duas cartas (exemplo: **Brasil** e **Japão**).
- Tratamento especial para atributos em que o **menor valor vence** (ex.: densidade demográfica).
- Exibição dos resultados parciais (vencedor de cada atributo) e do resultado final.

---

## 🏷️ Atributos disponíveis para comparação

1. População
2. Área
3. PIB
4. PIB per Capita
5. Densidade Demográfica

---

## 📊 Regras de comparação

- Para todos os atributos, vence o **maior valor**, **exceto** na **densidade demográfica**, onde vence o **menor valor**.
- Após comparar dois atributos, o programa soma os valores obtidos por cada país.
- O vencedor final é o país que obtiver a **maior soma**.
- Se as somas forem iguais, o resultado será **empate**.

---

## 🖥️ Exemplo de fluxo do programa

1. O programa apresenta dois países (Brasil e Japão).
2. O jogador escolhe o primeiro atributo para comparação.
3. O programa remove a opção escolhida e exibe os atributos restantes para a segunda escolha.
4. São realizadas as comparações de cada atributo escolhido.
5. O programa exibe o vencedor de cada atributo e o resultado final.

---

## 🔧 Requisitos

- Compilador C (como **GCC** ou **Clang**).
- Sistema operacional compatível com **C padrão** (Linux, Windows, macOS).

---

## ⚙️ Como compilar e executar

1. Salve o código em um arquivo chamado `supertrunfo.c`.
2. Compile o código com:
    
```bash
gcc supertrunfo.c -o supertrunfo
```
    
3. Execute o programa com:

```bash
./supertrunfo
```