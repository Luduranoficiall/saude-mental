# Arquitetura: Saúde Mental

## Decisão central

Eu construí HTML, CSS e JavaScript puros, sem framework, sem fonte externa e sem chamada de rede. O produto precisa abrir rápido, funcionar como arquivo estático e continuar fácil de auditar.

## Camadas

1. `assets/core.js` guarda regras puras. Ele funciona no navegador e no Node, o que permite testar a mesma lógica que a tela usa.
2. `assets/app.js` guarda estado, eventos, renderização e persistência.
3. `index.html` guarda estrutura semântica, rótulos, avisos e preço.
4. `assets/styles.css` guarda responsividade, foco visível e impressão.

## Modelo de dados

Cada registro guarda identificador e estes campos: data, como você descreve o dia, horas de sono anotadas por você, o que fez parte da rotina, com quem você conversou ou contou, nota livre, próximo cuidado que você combinou consigo ou com um profissional.

## Limite de produto, por desenho

Este produto é somente um registro pessoal de humor anotado e de rotina. Ele não é diagnóstico, não é terapia, não é tratamento, não gera escore clínico e não substitui psicólogo, psiquiatra, médico ou serviço de saúde. Se você precisa conversar, ligue para o CVV no 188, gratuito, 24 horas, sob sigilo, ou use o chat e o e-mail em cvv.org.br. Se houver risco imediato, procure agora o serviço de emergência da sua cidade ou o pronto atendimento mais próximo.

Eu deixei de fora, de propósito, qualquer campo ou cálculo que transformasse este registro em avaliação, prescrição ou promessa. O resumo conta somente registros, itens e minutos anotados pela própria pessoa.
## Fonte oficial do CVV

Eu conferi o telefone 188 na página oficial do CVV em 10 de dezembro de 2026: https://cvv.org.br/o-cvv/

A página oficial diz que o CVV, Centro de Valorização da Vida, é um serviço voluntário gratuito de apoio emocional e prevenção do suicídio, sob total sigilo e anonimato, com atendimento pelo telefone 188, 24 horas e sem custo de ligação, por chat, e-mail e pessoalmente. A mesma informação consta na página do Ministério da Saúde: https://www.gov.br/saude/pt-br/assuntos/saude-de-a-a-z/s/suicidio-prevencao

## Segurança

A página declara Content Security Policy restritiva em meta. Todo texto da pessoa passa por escape de HTML antes da renderização. O CSV usa aspas, dobra aspas internas, neutraliza campo iniciado por sinal de fórmula e só baixa depois de um aviso de que é texto puro. Não há `eval`, script externo ou envio de dados. A CSP em meta não substitui cabeçalhos do servidor em uma publicação futura.

## Acessibilidade e responsividade

Eu usei rótulo em cada campo, link para pular ao conteúdo, foco visível, mensagens com `aria-live`, contraste forte e uma coluna no celular.

## Persistência

A chave `luduran.saude-mental.v1` guarda os registros no localStorage, sem criptografia própria. Eu digo isso na página, porque localStorage não é cofre. A leitura inválida volta para estado vazio sem quebrar a página. Não há sincronização entre aparelhos.

## Testes

`tests/test.js` usa apenas o módulo `assert` do Node e prova validação, datas, semana, resumo, escape e CSV. A conferência visual e de teclado continua necessária antes de qualquer publicação.
