# Saúde Mental

Eu sou Lucas Duran, fundador da Luduranoficiall, e criei este produto web. Eu criei este registro simples para você anotar, com as suas palavras, como foi o dia e o que fez parte da rotina. Ele não avalia você e não tira conclusão nenhuma sobre a sua saúde.

## Preço

* Português: a partir de R$ 39,90.
* Inglês: from US$ 8.
* Espanhol: desde 7 €.

## O que eu entrego

* Registro por dia, com a descrição do dia escolhida por você, inclusive a opção de não classificar.
* Horas de sono anotadas por você, rotina, apoio, nota livre e próximo cuidado.
* Contagem simples de registros, sem média de humor, sem escore e sem conclusão sobre a sua saúde.
* Bloco de ajuda no topo da página, com CVV 188 e incentivo a procurar profissional.
* Busca, edição, exclusão, CSV e impressão ou PDF pelo navegador, com aviso de que o arquivo exportado é texto puro.
* Página responsiva, navegável por teclado e sem biblioteca externa.

## Limite importante

Este produto é somente um registro pessoal de humor anotado e de rotina. Ele não é diagnóstico, não é terapia, não é tratamento, não gera escore clínico e não substitui psicólogo, psiquiatra, médico ou serviço de saúde. Se você precisa conversar, ligue para o CVV no 188, gratuito, 24 horas, sob sigilo, ou use o chat e o e-mail em cvv.org.br. Se houver risco imediato, procure agora o serviço de emergência da sua cidade ou o pronto atendimento mais próximo.
## Fonte oficial do CVV

Eu conferi o telefone 188 na página oficial do CVV em 10 de dezembro de 2026: https://cvv.org.br/o-cvv/

A página oficial diz que o CVV, Centro de Valorização da Vida, é um serviço voluntário gratuito de apoio emocional e prevenção do suicídio, sob total sigilo e anonimato, com atendimento pelo telefone 188, 24 horas e sem custo de ligação, por chat, e-mail e pessoalmente. A mesma informação consta na página do Ministério da Saúde: https://www.gov.br/saude/pt-br/assuntos/saude-de-a-a-z/s/suicidio-prevencao

## Privacidade honesta

Eu salvo os dados somente no localStorage do navegador usado, sem criptografia própria. Não há conta, servidor de dados, rastreador ou sincronização. Quem usa o aparelho desbloqueado pode ler os registros. Limpar os dados do navegador apaga os registros. O CSV é texto puro, sem senha, e serve como cópia manual privada.

## Como rodar

Abra `index.html` em um navegador moderno ou sirva a pasta com qualquer servidor estático. Não há etapa de instalação nem dependência de rede.

## Testes

Com Node instalado, rode:

```bash
node tests/test.js
```

## Estrutura

* `index.html`: página e textos.
* `assets/styles.css`: visual responsivo e impressão.
* `assets/core.js`: regras puras e testáveis.
* `assets/app.js`: tela, eventos e localStorage.
* `tests/test.js`: testes em Node.
* `docs/arquitetura.md`: decisões e limites.

## Contato

Eu atendo por texto no WhatsApp: https://wa.me/5512996262600

Luduranoficiall. CNPJ MEI 65.222.435/0001-26.
