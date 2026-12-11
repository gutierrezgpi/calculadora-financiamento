# Calculadora de financiamento

App simples em **React Native (Expo)** para calcular o valor total e o valor da parcela de uma compra parcelada. Projeto de estudo de 2024.

## Como funciona

Você informa o valor, a taxa (%) e a quantidade de parcelas. O app soma a taxa uma única vez sobre o valor e divide pelo número de parcelas:

```text
total   = valor + valor × taxa / 100
parcela = total / parcelas
```

É um cálculo de taxa fixa sobre o total, não a Tabela Price nem o SAC usados em financiamentos bancários.

## Rodar

```bash
npm install
npx expo start          # abre no celular pelo Expo Go
npx expo start --web    # abre no navegador
```

## Tecnologia

Expo 49, React Native 0.72 e React Native Web.

## Licença

MIT
