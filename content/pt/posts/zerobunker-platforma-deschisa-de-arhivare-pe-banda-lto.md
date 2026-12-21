---
title: "ZeroBunker: criei uma plataforma aberta de arquivo em fita LTO"
date: 2026-12-21T13:55:00+02:00
image: '/images/zerobunker-app.png'
tags: ['zerobunker', 'lto', 'backup', 'open-source']
---

Criei o [ZeroBunker](https://zerobunker.eu), uma plataforma open source em que **quem tiver equipamento LTO pode tornar-se fornecedor de arquivo a longo prazo**, aos preços que define por si próprio.

## De onde partiu

Partiu de uma necessidade minha. Trabalho com inteligência artificial e junto muitos dados: conjuntos de treino, modelos, arquivos que não abro durante meses, mas que não posso perder.

O armazenamento na nuvem paga-se todos os meses, para sempre, e todos os dados ficam numa única empresa. **Eu queria o contrário: pagar uma vez e ter os dados em vários sítios, com pessoas diferentes.**

A fita LTO foi feita para isso. O cartucho escreve-se uma vez e fica na prateleira, desligado de qualquer rede. Não consome eletricidade e não pode ser atacado à distância.

## O que é o ZeroBunker

O ZeroBunker não é uma empresa de armazenamento. É software open source (licença AGPL-3.0) e um diretório público de fornecedores independentes.

Cada fornecedor tem o seu equipamento, o seu país, os seus preços e as suas contas de pagamento. A plataforma não tem cartuchos, não recebe dinheiro e não cobra comissão.

Os ficheiros são cifrados no teu computador, na aplicação de desktop, antes de saírem. **Nem o fornecedor nem a plataforma os conseguem ler.** A palavra-passe do cofre e o código de arquivo ficam só contigo. Se os perderes, ninguém os consegue recuperar.

Pagas à entrada, diretamente ao fornecedor: o espaço de carregamento temporário e o arquivo. Enquanto os dados estão na fita não pagas nada. Só pagas mais se precisares de recuperação.

## Qualquer pessoa com equipamento LTO pode ser fornecedor

Se tiveres uma unidade LTO e um sítio onde guardar os cartuchos offline, podes candidatar-te. Precisas ainda de um espaço de armazenamento compatível com S3 para o carregamento temporário e de um método de pagamento: uma conta Stripe para cartão ou uma carteira Bitcoin.

**Os preços decides tu.** Não há uma tabela imposta pela plataforma. O dinheiro vai diretamente para a tua conta.

Cada pedido é verificado e aprovado antes de aparecer no diretório. Depois da aprovação, o fornecedor confirma todos os meses que tem todos os cartuchos. Quem não confirmar sai da lista, e os incidentes ficam no histórico público dele, que ele não consegue apagar.

O diretório acabou de abrir e ainda não tem fornecedores aprovados. Se tiveres o equipamento, podes estar entre os primeiros.

## A minha regra: os dados em três sítios

Os dados que importam devem estar em três sítios, não num só.

1. **Primeira cópia num fornecedor ZeroBunker.**
2. **Segunda cópia noutro fornecedor ZeroBunker**, de preferência de outro país. A aplicação deixa-te escolher até três fornecedores e cada um guarda uma cópia completa.
3. **Terceira cópia em tua casa.** Pede ao fornecedor que te envie para casa um cartucho LTO com o teu arquivo. Isto trata-se diretamente com ele, não através da plataforma.

Se um fornecedor desaparecer, fica-te o outro. Se desaparecerem os dois, tens o cartucho no armário. **Assim tens a certeza de que não perdes os dados.**

## A plataforma não oferece qualquer garantia

Digo-o diretamente: **o ZeroBunker não garante nada.** É uma plataforma aberta para toda a gente. A confirmação mensal é a declaração do fornecedor; ninguém vai contar-lhe os cartuchos.

O que a plataforma oferece é transparência: código que podes ler, cifragem feita no teu lado e o histórico público de cada fornecedor. Por isso insisto nas três cópias. A segurança vem de os teus dados estarem em vários sítios, não de uma promessa.

## Onde o encontras

A aplicação está em [zerobunker.eu](https://zerobunker.eu), para macOS, Windows e Linux. O código está no GitHub: [a aplicação de desktop](https://github.com/ZeroBunker/ZeroBunker) e [o servidor](https://github.com/ZeroBunker/backend).

Se tens dados para guardar a longo prazo, dá uma vista de olhos ao projeto. Se tens equipamento LTO, candidata-te e define os teus preços.
