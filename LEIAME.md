# Nível de Serviço — repaginação (v3.18.0)

Modelo interativo da repaginação do app **Nível de Serviço** (B2C Suporte).
**Todos os números são fictícios**: o app não lê nenhum arquivo de dados. Serve para ver e testar o novo layout antes de ele ir para o app oficial.

O app antigo (v3.7.2, que lia o `data.txt` e o `sistemas.txt`) está guardado na branch **`app-antigo-3.7.2`**.
Os arquivos `data.txt` e `sistemas.txt` continuam na pasta, mas este modelo não os usa.

## O que tem na tela
- **Abas B2C · Manobra · COE** e a barra **Dia · Semana · Mês** igual em todas.
- **Faixa das bases** no topo (verde = atualizadas; laranja = desatualizadas, com n/total). Toque para abrir a lista.
- **Todos · CO · TEL** dentro da página (B2C).
- **Card principal**: NS do período, gráfico de recebidas (barras empilhadas + linha laranja do NS) e gráfico do NS com a meta. Período incompleto aparece listrado.
- **Problemas sistêmicos** logo abaixo, nas mesmas colunas dos gráficos.
- **Composição** (por frente, por canal, acionamentos) e **tabela** com Dias, variação e NS.
- **Limpar filtros** (canto superior direito): só fica ativo fora da data mais recente.
- **Compartilhar** (botão redondo, canto inferior direito): manda exatamente o que está na tela, ou o resumo completo, para WhatsApp ou Teams (texto ou imagem).

## Botão voltar do celular
Não fecha o app de cara. A ordem é:
1. fecha a janela aberta (compartilhar, chamados; no detalhe de um chamado, volta para a lista);
2. fecha o menu de dia da semana;
3. recolhe a lista das bases;
4. volta para a data mais recente;
5. só então pergunta **"Sair do Nível de Serviço?"** (voltar de novo ou **Sair** fecha).

## Testes de cenário (pela URL)
- `?bases=atraso`: bases desatualizadas.
- `?manobra=atraso`: manobra com dados até um dia antes.
- `?sem=TEL,MAN,COE,FRENTES`: simula partes sem dados (a aba ou o bloco somem sem quebrar a tela).

## Compartilhar o link
O link mostra a imagem de prévia (`og-image.png`, 1200×630) no WhatsApp, Teams e redes sociais.

## Versão
A versão fica em dois lugares: `APP_VERSION` no `index.html` e `VERSION` no `sw.js`.
Ao mudar, troque nos dois; o service worker apaga o cache da versão anterior.
