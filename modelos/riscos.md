# Riscos e o que segura cada um

Base: as [políticas de spam do Google](https://developers.google.com/search/docs/essentials/spam-policies#link-spam) (conferidas em 27/11/2026). Elas chamam de *link spam* criar links "principalmente para manipular a posição na busca", e dão como exemplo comprar ou vender link, trocar bens ou serviços por link, troca excessiva de links ("linka pra mim que eu linko pra você") e **páginas de parceiros feitas só para trocar links**. A Rede existe para não cair em nenhum desses.

| Risco | Proteção |
|---|---|
| Virar página de parceiros "só para trocar links" | Cada página conta uma história real, escrita para quem lê: quem é a pessoa, o que faz, um caso de IA com prova. Sem caso, não entra |
| Link pago aos olhos do Google | Ninguém paga pela página e a página diz isso. Se um dia houver pagamento, permuta ou contrapartida ligada à página, o link do parceiro passa a sair com `rel="sponsored"`, como o Google pede para [links pagos](https://developers.google.com/search/docs/crawling-indexing/qualify-outbound-links) |
| Exigir link de volta | Nunca é condição, e o convite diz isso. O Google lista "exigir um link como parte de um contrato ou termo" como link spam |
| Links recíprocos em massa | Não pedir nem sugerir link de volta. Se o parceiro quiser citar a comunidade, que seja dentro de um texto dele, com o nome da marca, não num bloco de "parceiros" |
| Alguém dizer que um site é dele sem ser | Prova de posse: arquivo `.txt` só com o slug, registro DNS TXT ou meta dentro do `<head>`. Página genérica que responde a tudo não passa. Endereço grátis (netlify.app, wordpress.com, wixsite.com…) é recusado, porque qualquer um cria um com o nome que quiser |
| Agência ou webdesigner cadastra o site de um cliente em nome próprio | O nome da empresa da ficha tem que aparecer no site (rodapé, CNPJ, contato) |
| Domínio vendido com a prova junto | O verificador não percebe. Na rechecagem, abrir o site e ver se ainda é a mesma empresa |
| Site invadido, com spam, ou que muda de ramo (aposta, adulto) | Na rechecagem, abrir o site à mão. Achou, tira na hora |
| Rechecagem esquecida | Rodar o verificador com a lista toda de tempos em tempos (o ideal é um timer mensal que avisa quem falhou). Enquanto não houver timer, a página diz "de tempos em tempos", não "todo mês" |
| Site atrás de antibot (Cloudflare) | Arquivo `.txt` ou DNS passam mesmo com a página inicial bloqueada; 403/503 vira aviso para conferir à mão |
| Muitas páginas iguais | Texto único para cada parceiro, escrito pela comunidade, nunca copiado do "sobre" do site dele. O Google chama de *scaled content abuse* gerar muitas páginas sem valor para quem lê |
| Resultado inventado publicado em nome da comunidade | Resultado só com prova (print, número, link). Sem prova, vai como frase do parceiro. Na dúvida, corta |
| Setor regulado (saúde, advocacia, finanças) | Sem promessa de resultado; revisão com mais cuidado; o conselho de classe tem regra própria de publicidade |
| Dados pessoais (LGPD): nome, foto, caso | Aprovação por escrito do texto final, já traduzido. Pedido de retirada atendido no mesmo dia |
| Parecer vínculo comercial ou de trabalho | Página e convite dizem: sem custo, sem contrato, sem parceria comercial, sem vínculo de trabalho |
| Parceiro deixa de ser membro | Ser membro dá o direito de pedir; a página fica pelo mérito e não sai só porque a assinatura acabou (assim ninguém "paga pela página"). Quem cuida da comunidade pode desligar uma página na revisão |
| Texto do parceiro com código | A página mostra texto puro. O único link é o site, validado antes de publicar |
| Dados estruturados exagerados | O JSON-LD descreve a empresa do parceiro como organização própria, sem dizer que ela é membro ou sócia da comunidade |
