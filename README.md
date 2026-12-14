# Inspeção IA — cópia de teste com IA

Cópia do app de inspeção estrutural que usa IA para sugerir, a partir das fotos de cada item, o elemento, o material, a manifestação, a causa, a origem e uma descrição. O inspetor confere antes de salvar.

A IA é o **Gemini, do Google, no plano grátis** (sem cartão). No plano grátis, o Google pode usar as fotos enviadas para melhorar os produtos dele; evite fotografar documentos, rostos e placas. O **Claude** fica como opção paga.

**Abrir:** https://lauraduarte1007-sys.github.io/Inspe-o-campo-IA/

- O app principal (https://lauraduarte1007-sys.github.io/Inspecao-campo/) não é alterado por esta cópia.
- Os dados ficam separados: coleções `ia_` no mesmo projeto Firebase, banco local próprio no aparelho e liberações próprias. Para entrar, use a mesma matrícula e senha do app principal; a primeira pessoa a entrar vira administradora da cópia.
- As regras de segurança (`firestore.rules`) incluem o app principal e esta cópia. Publique o arquivo inteiro em *Firebase → Firestore Database → Regras*.
- A IA passa pelo servidor da pasta [`servidor-ia`](servidor-ia/LEIA-ME.md), no Cloudflare (grátis), que guarda a chave da IA. O endereço dele fica em `config.js` (campo `ia.url`): hoje, `https://inspecao-ia.laura-duarte1007.workers.dev`. Sem esse endereço, a cópia funciona sem IA.

## Acompanhamento das anomalias

Na tela inicial, o botão **Acompanhamento das anomalias** abre todas as anomalias de todos os prédios num lugar só:

- resumo geral e por prédio: abertas, em andamento, concluídas, atrasadas e % concluído;
- filtros por prédio e por status, e ordem por prazo, risco ou GUT;
- em cada anomalia: **carrossel com todas as fotos do item** (toque para ver em tela cheia e deslize entre elas), **status** (aberta, em andamento, concluída), **prazo** (vem do modelo pelo risco e pela GUT; pode ser trocado), **data de conclusão** e **atualizações com data** (linha do tempo do que foi feito, com quem registrou). Tudo sincroniza com a equipe na hora;
- **Exportar compilado (.xlsx)**: planilha no padrão do relatório de inspeção, com as abas **Compilação** (indicadores e uma linha por prédio, com totais), **Acompanhamento** (uma linha por anomalia; colunas em amarelo para preencher e situação calculada por fórmula), **Registro fotográfico** (as fotos de cada anomalia lado a lado, com legenda; a coluna Fotos do Acompanhamento leva até elas) e **Critérios** (faixas de risco e de GUT do modelo, usadas nas fórmulas).

Itens de bom estado e pontos cegos não contam como anomalias. Uma anomalia concluída deixa de contar como prazo vencido na lista de inspeções.

Sem sinal, a cópia continua funcionando: os pedidos para a IA ficam na fila e são feitos quando a internet volta. Se a cota grátis do dia acabar, os itens também ficam na fila e a IA os analisa quando a cota renovar (de madrugada).

## Câmera com zoom

A câmera do app tem zoom: afaste dois dedos na imagem (pinça) ou toque nos botões 1×, 2×… acima do disparador. Quando o navegador libera o zoom da própria câmera do celular (Chrome no Android), o app usa esse zoom, que mantém a qualidade. Nos outros casos, o app amplia o centro da imagem até 3×, e a foto sai com o mesmo recorte que aparece na tela. O zoom volta a 1× sempre que a câmera é aberta.

## Limite de fotos

Cada inspeção leva até 4 fotos gerais do ativo, e cada item, até 2 fotos. Se forem escolhidas mais fotos na galeria, as que passam do limite ficam de fora, com um aviso na tela. Itens registrados antes desse limite, com mais de 2 fotos, continuam com todas as fotos no app, mas a planilha leva só as 2 primeiras; o item e a aba Relatório avisam.

## Ensaios

Cada item pode ter vários ensaios complementares (botão "+ Adicionar ensaio"). Em cada um: o ensaio, Informações do ensaio (resultados), Observações do ensaio, Evidência (nº do laudo, arquivo ou link) e até 2 fotos de evidência, pela câmera ou pela galeria. Na planilha, os ensaios saem na coluna do ensaio, um por linha; quando algum ensaio tem resultado, evidência ou foto, a tabela ganha colunas no fim, sob RESULTADOS DOS ENSAIOS (informações, observações, evidências e fotos de evidência). As fotos de evidência também vão para o backup completo e para o .zip de fotos. Ao duplicar um item, os ensaios vão sem resultados nem fotos.
