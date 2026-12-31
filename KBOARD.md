# KBoard

Teclado pessoal da Karina, baseado no [HeliBoard](https://github.com/HeliBorg/HeliBoard)
(teclado aberto derivado do AOSP/OpenBoard), sob a licença GPL-3.0.
Os créditos e as licenças originais do HeliBoard foram mantidos intactos;
veja `LICENSE`, `LICENSE-Apache-2.0` e o `README.md` original.

## O que muda nesta versão

- Nome do aplicativo: **KBoard**, com visual padrão azul-ciano sobre grafite.
- Identificador próprio do aplicativo: `br.com.karina.kboard`
  (pode ser instalado ao lado do HeliBoard original, sem conflito).
- **Sem permissão de internet no teclado**: o que é digitado não sai do celular.
- **Sem permissão de contatos**: a função de sugerir nomes da agenda foi
  desativada e não aparece nas configurações.

## IA (planejado, ainda não implementado)

As funções de IA (corrigir, traduzir, mudar o tom, responder) serão
adicionadas em etapa seguinte, com uma regra fixa: a IA só processa o texto
quando a Karina tocar no botão da ação, usando a chave própria dela,
guardada somente no celular. Nada do que é digitado será enviado
automaticamente, e os botões de IA ficarão bloqueados em campos de senha.
