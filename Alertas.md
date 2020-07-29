## Sobre os Alertas

Alerta é a identificação de indivíduos dentro de condições específicas, considerando seus atributos como _Pessoas_ e/ou _Atividades_ registradas ou não.

### Entenda:

1. Todos os alertas identificados são registrados na tabela `pessoas_alertas`.

2. As ações dos usuários relacionadas a um alerta já identificado são registrados na tabela  `pessoas_alertas_acoes`.

3. Um alerta pode ser gerado de forma automática, a partir do import de atividades ou manualmente pelo usuário na própria interface.

4. Cada tipo de alerta deve receber um nome único.Este alerta tipo de alerta terá uma view com seu nome, a qual deverá descrever a condição para identificação dos indivíduos.

5. As _views_ dos alertas sempre terão como parâmetro registros feitos nas tabelas `pessoas` e `fatos`, eventualmente outras tabelas serão consultadas, entretanto sempre vinculadas a essas duas principais.

6. A _view_ `vw_automatico`, tem a função de disparar as views de cada alerta sempre que existir um novo _import_ de dados referente a atividades.

7. Já a _view_ `vw_automatico_unico`, tem o papel de garantir que, caso um indivíduo já tenha sido identificado em um tipo de alerta não haja duplicidade da mesma ocorrência.

8. Portanto, para criar, alterar ou excluir um alerta, deve-se modificar 3 views: A _view_ específica do alerta `(vw_nomeDoAlerta)`, `vw_automatico` e `vw_automatico_unico`.

9. Por último e não menos importante, cada tipo de alerta criado deve ter ao menos uma classe, a qual servirá como caminho para apresentação dos resultados ao usuário.

## Páginas Relacionadas

[Como criar Alertas](https://github.com/manduerick/alertaspi/wiki/Como-criar-Alertas)