NOTA - este runbook ainda está em discussão e precisa da aprovação final da equipe

# Responsabilidades diárias de gerenciamento de pendências: 
1. Certifique-se de que todos os problemas que você vê no Slack, e-mail ou de outra forma sejam incluídos no github como issues (pelo autor original ou copiando/colando/criando novos).
2. Veja todos os problemas não triados na [project board](https://github.com/orgs/hackclub/projects/32). 
3. Siga o processo de triagem de um único issue abaixo.

# Gerenciando um único issue 
1. Se o issue combinar vários problemas em um único issue, divida o problema em suas partes constituintes criando novos issues (que serão triados seguindo esse mesmo fluxo), feche o issue e pare aqui. 
2. Certifique-se de que o issue está devidamente etiquetado com uma das seguintes etiquetas: 
   * **feature request** - adicionar funcionalidade adicional 
   * **bug** - problema com produto existente 
   * **tech debt** - Descreve um problema que foi enviado pela engenharia relacionado à saúde do código do projeto

3. Olhe o conteúdo do issue e certifique-se de que haja detalhes suficientes para explicar o problema (informações suficientes para que as pessoas possam entender/trabalhá-las). Se necessário, entre em contato com o autor do issue para obter esclarecimentos. Se uma quantidade razoável de informações não puder ser recuperada sobre um problema, feche o issue com um comentário e pare aqui. 
4. Use seu bom senso para atribuir uma [complexidade](#Complexidade) ao issue. Se a complexidade for baixa, adicione a etiqueta “good first issue”. 
5. Se for uma feature request, atribua o problema a um membro da equipe de produto para aprovação e atribuição de prioridade. Se a não for aprovado, feche o problema e pare aqui. 
6. Se for um bug, faça o possível para calcular a [prioridade](#Prioridade) do issue. Se não for extremamente óbvio e exigir uma opinião sobre o produto, atribua o problema ao líder do projeto para priorização. 
7. Se este for um issue de tech debt e o issue ainda não estiver priorizado, peça feedback da engenharia sobre qual deve ser sua [prioridade](#Prioridade). 
8. Altere o campo de status (ou arraste o problema na visualização do projeto) para a Fila de trabalho.

# Definições

### Complexidade
* **Easy(Fácil)** ~uma linha de código/correções pequenas
* **Medium(Médio)** 4-8 hrs
* **Hard(Difícil)** > 8 hrs

### Prioridade
* **Low(Baixa)** - pode facilmente viver sem isso
* **Medium(Média)** - lista de desejos
* **High(Alta)** - chato; embarrassador
* **Blocker** - fazer ou morrer