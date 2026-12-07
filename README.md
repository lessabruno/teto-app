<p>
  <a href="https://appteto.com.br">
    <picture>
      <source media="(prefers-color-scheme: dark)" srcset="https://appteto.com.br/imprensa/arquivos/logo-teto-claro.svg">
      <source media="(prefers-color-scheme: light)" srcset="https://appteto.com.br/imprensa/arquivos/logo-teto.svg">
      <img alt="Teto" src="https://appteto.com.br/imprensa/arquivos/logo-teto.svg" height="48">
    </picture>
  </a>
</p>

# Teto — Controle de Gastos do Cartão (Android)

O **Teto** é um aplicativo Android que anota os gastos do cartão de crédito automaticamente a partir das notificações que o próprio banco já envia no celular — **sem senha de banco, sem Open Finance e sem servidor**.

- Site oficial: https://appteto.com.br
- Google Play (teste aberto): https://play.google.com/store/apps/details?id=app.teto&referrer=utm_source%3Dgithub%26utm_medium%3Drepo%26utm_campaign%3Dteto_app
- Guias práticos sobre cartão e fatura: https://appteto.com.br/guias/
- Política de privacidade: https://appteto.com.br/privacidade/

## Como funciona

1. **Captura local:** lê apenas os avisos dos apps de banco, cartão ou carteira digital que você marcar (ou SMS/WhatsApp de remetentes de banco, se ativar).
2. **Aviso antes do teto:** define um teto por categoria e alerta na hora da compra quando o limite está perto de estourar, mesmo com o app fechado.
3. **Conferência de fatura:** importa faturas em PDF (com texto) ou CSV direto no aparelho, sem duplicar o que já entrou pela notificação.
4. **Privacidade:** zero cadastro, zero backend, zero anúncios. Backup opcional cifrado com senha (`AES-256-GCM`) direto para o seu próprio Google Drive.

## Reportar formato de banco ou sugerir melhorias

Cada banco escreve a notificação de compra de um jeito (e às vezes muda o texto sem avisar).

- Se um aviso não for reconhecido de primeira, você pode ensinar o formato com um toque dentro do app (em **Conferir**).
- Também pode abrir uma **Issue** aqui informando o nome do banco e um exemplo mascarado da notificação (sem dados pessoais ou número de cartão), ou escrever para `contato@appteto.com.br`.

## Modelo

- **45 dias grátis** com todos os recursos liberados.
- Depois, **compra única pela Google Play**, sem assinatura (R$ 29,90 durante o teste aberto; R$ 59,90 no lançamento oficial em 4 de janeiro de 2027).
