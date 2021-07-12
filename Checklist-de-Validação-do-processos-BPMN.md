<table>
    <thead>
        <tr>
            <th rowspan=2>Nº</th>
            <th rowspan=2>Descrição</th>
            <th colspan=4>Checagem</th>
        </tr>
<tr>
            <th>Sim</th>
            <th>Não</th>
            <th>N/A</th>
        </tr>
    </thead>
    <tbody>
<tr>
            <th colspan=5>Grupo de Verificação Estática</th>
        </tr>
        <tr>
            <td>1</td>
            <td>Todas as atividades estão claramente descritas? Eles são fáceis de entender?</td>
            <td>x</td>
            <td></td>
            <td></td>
        </tr>
        <tr>
            <td>2</td>
            <td>Existe alguma atividade cuja descrição deva fornecer mais informações?</td>
            <td></td>
            <td>x</td>
            <td></td>
        </tr>
        <tr>
            <td>3</td>
            <td>Cada atividade fornece, exclusivamente, as informações suficientes e necessárias para ser corretamente entendida? Existe alguma informação desnecessária, embora eventualmente correta?</td>
            <td>x</td>
            <td></td>
            <td></td>
        </tr>
<tr>
            <td>4</td>
            <td>Alguma atividade descreve detalhes operacionais fora do contexto de modelagem de processos de negócios, como algoritmos de software ou tarefas executadas e gerenciadas por terceiros?</td>
            <td></td>
            <td>x</td>
            <td></td>
        </tr>
<tr>
            <td>5</td>
            <td>Alguma atividade do modelo representa, de fato, um evento de processo?</td>
            <td>x</td>
            <td></td>
            <td></td>
        </tr>
<tr>
            <td>6</td>
            <td>Alguma atividade deve ser desmembrada em duas ou mais atividades (ou mesmo em um novo processo) para ficar de acordo com o nível de abstração seguido pelo modelo?</td>
            <td></td>
            <td>x</td>
            <td></td>
        </tr>
<tr>
            <td>7</td>
            <td>Alguma atividade se refere a um processo / subprocesso inexistente?</td>
            <td></td>
            <td>x</td>
            <td></td>
        </tr>
<tr>
            <td>8</td>
            <td>Qualquer atividade deve ser representada como uma chamada de processo / subprocesso?</td>
            <td></td>
            <td>x</td>
            <td></td>
        </tr>
<tr>
            <td>9</td>
            <td>Os modelos de pools e pistas estão claramente descritos e livres de informações desnecessárias? É possível identificar cada um na descrição do processo de negócio?</td>
            <td></td>
            <td></td>
            <td>x</td>
        </tr>
<tr>
            <td>10</td>
            <td>Existe alguma atividade associada a piscina / pista incorreta?</td>
            <td></td>
            <td></td>
            <td>x</td>
        </tr>
<tr>
            <td>11</td>
            <td>Cada anotação é descrita de forma clara e correta, contendo apenas informações relevantes sobre o processo de negócio?</td>
            <td>x</td>
            <td></td>
            <td></td>
        </tr>
<tr>
            <td>12</td>
            <td>Existe alguma anotação no modelo que deva ser representada como um evento ou mesmo como uma atividade?</td>
            <td></td>
            <td>x</td>
            <td></td>
        </tr>
<tr>
<th colspan=5>Grupo de Verificação do Fluxo do Processo</th>
</tr>
<tr>
            <td>13</td>
            <td>Cada sequência composta por duas atividades pode ser interpretada de forma clara, permitindo o entendimento de todo o processo de negócio descrito no modelo? Não há sequência de atividades confusa ou incompleta?</td>
            <td>x</td>
            <td></td>
            <td></td>
        </tr>
        <tr>
            <td>14</td>
            <td>Cada sequência de atividades está de acordo com o processo de negócio?</td>
            <td>x</td>
            <td></td>
            <td></td>
        </tr>
        <tr>
            <td>15</td>
            <td>Existe alguma atividade no modelo fora do escopo do processo?</td>
            <td></td>
            <td>x</td>
            <td></td>
        </tr>
        <tr>
            <td>16</td>
            <td>Existe alguma atividade relevante para o processo de negócio omitida do modelo? </td>
            <td></td>
            <td>x</td>
            <td></td>
        </tr>
        <tr>
            <td>17</td>
            <td>Deve alguma porta de decisão (exclusiva, inclusiva ou complexa) no modelo ser de fato representada como uma porta paralela ou vice-versa?</td>
            <td>x</td>
            <td></td>
            <td></td>
        </tr>
        <tr>
            <td>18</td>
            <td>Existe algum fork, join ou merge entre dois ou mais fluxos de atividades que não devam ser sincronizados (controlados)? Existe algum fork, join ou merge no modelo que deve ser sincronizado?</td>
            <td>x</td>
            <td></td>
            <td></td>
        </tr>
        <tr>
            <td>19</td>
            <td>Todas as portas (condições) exigidas nas portas de decisão são fornecidas corretamente (claramente descritas e livres de informações desnecessárias)? Todas essas condições são viáveis do ponto de vista do processo de negócios?</td>
            <td>x</td>
            <td></td>
            <td></td>
        </tr>
        <tr>
            <td>20</td>
            <td>Existe alguma porta padrão redundante no modelo, visto que as outras portas do mesmo gateway podem abranger todas as alternativas possíveis?</td>
            <td></td>
            <td>x</td>
            <td></td>
        </tr>
        <tr>
            <td>21</td>
            <td>Existe algum gateway exclusivo composto por um conjunto de portas não exclusiva?</td>
            <td></td>
            <td>x</td>
            <td></td>
        </tr>
        <tr>
            <td>22</td>
            <td>Existe algum gateway baseado em eventos exclusivo no qual uma ou mais portas baseadas em eventos são na verdade portas baseadas em dados simples?</td>
            <td></td>
            <td>x</td>
            <td></td>
        </tr>
        <tr>
            <td>23</td>
            <td>Existe algum gateway baseado em eventos exclusivo composto de um único gateway baseado em eventos?</td>
            <td>x</td>
            <td></td>
            <td></td>
        </tr>
        <tr>
            <td>24</td>
            <td>Existem atividades concorrentes também representadas como não concorrentes no modelo? </td>
            <td></td>
            <td>x</td>
            <td></td>
        </tr>
        <tr>
            <td>25</td>
            <td>Todos os eventos condicionais, de erro, cancelamento, temporizador, mensagem, link e sinal estão descritos de forma clara e correta no modelo?</td>
            <td></td>
            <td></td>
            <td>x</td>
        </tr>
        <tr>
            <td>26</td>
            <td>Existe algum evento do processo de negócio omitido do modelo?</td>
            <td></td>
            <td>x</td>
            <td></td>
        </tr>
        <tr>
            <td>27</td>
            <td>Qualquer evento de recepção deve ser caracterizado como um evento de arremesso (ou vice-versa)?</td>
            <td></td>
            <td>x</td>
            <td></td>
        </tr>
        <tr>
            <td>28</td>
            <td>Todos os eventos do modelo estão associados a um tipo de evento adequado? </td>
            <td>x</td>
            <td></td>
            <td></td>
        </tr>
        <tr>
            <td>29</td>
            <td>É possível identificar a origem de cada evento de sinal e link recebido por todas as atividades do modelo?</td>
            <td>x</td>
            <td></td>
            <td></td>
        </tr>
        <tr>
            <td>30</td>
            <td>Existe algum evento de sinalização que deva ser melhor caracterizado como evento de mensagem?</td>
            <td></td>
            <td></td>
            <td>x</td>
        </tr>
        <tr>
            <td>31</td>
            <td>Existe algum evento de erro que deva ser mais bem caracterizado como evento de cancelamento?</td>
            <td></td>
            <td>x</td>
            <td></td>
        </tr>
        <tr>
            <td>32</td>
            <td>Todos os eventos de erro representam adequadamente os erros na execução do processo de negócios?</td>
            <td></td>
            <td></td>
            <td>x</td>
        </tr>
        <tr>
            <td>33</td>
            <td>Todas as tecnologias de envio e recebimento de mensagens estão corretamente descritas nos eventos do modelo?</td>
            <td></td>
            <td></td>
            <td>x</td>
        </tr>
        <tr>
            <td>34</td>
            <td>Existe algum evento temporizador não efetivamente baseado em uma condição temporal? Existe algum evento de cronômetro com base na condição temporal cíclica, embora o processo de negócios tenha especificado uma data / hora específica para que aconteça (ou vice-versa)?</td>
            <td></td>
            <td></td>
            <td>x</td>
        </tr>
        <tr>
            <td>35</td>
            <td>Existe algum evento múltiplo no modelo não conectado a dois ou mais eventos de processo distintos?</td>
            <td></td>
            <td></td>
            <td>x</td>
        </tr>
        <tr>
            <td>36</td>
            <td>Deve haver algum evento condicional no modelo implementado como porta de decisão ou vice-versa?</td>
            <td></td>
            <td>x</td>
            <td></td>
        </tr>
        <tr>
            <td>37</td>
            <td>Todos os eventos de compensação estão associados às atividades de compensação corretas?</td>
            <td></td>
            <td></td>
            <td>x</td>
        </tr>
        <tr>
            <td>38</td>
            <td>Existe alguma piscina / via negligenciada no modelo, omitindo (por exemplo) um departamento, função ou área descrita no processo de negócio?</td>
            <td></td>
            <td></td>
            <td>x</td>
        </tr>
        <tr>
            <td>39</td>
            <td>Existem atividades semelhantes / idênticas no modelo realizadas por piscinas / pistas diferentes?</td>
            <td></td>
            <td></td>
            <td>x</td>
        </tr>
        <tr>
            <td>40</td>
            <td>Todas as transações de modelo suportam todas as condições BPMN para serem caracterizadas como tal?</td>
            <td></td>
            <td></td>
            <td>x</td>
        </tr>
        <tr>
            <td>41</td>
            <td>Cada subprocesso de loop apresenta apenas as tarefas que devem ser repetidas nas condições fornecidas?</td>
            <td></td>
            <td></td>
            <td>x</td>
        </tr>
        <tr>
            <td>42</td>
            <td>Todas as condições dos subprocessos do loop são fornecidas corretamente (claramente descritas e sem informações desnecessárias)? Todas essas condições são viáveis a partir do processo de negócios?</td>
            <td></td>
            <td></td>
            <td>x</td>
        </tr>
        <tr>
            <td>43</td>
            <td>Existe algum subprocesso de loop serial que deva ser implementado como paralelo ou vice-versa?</td>
            <td></td>
            <td></td>
            <td>x</td>
        </tr>
        <tr>
            <td>44</td>
            <td>Existe alguma atividade ad hoc incompleta ou mesmo classificada incorretamente como ad hoc?</td>
            <td></td>
            <td></td>
            <td>x</td>
        </tr>
        <tr>
            <td>45</td>
            <td>Cada grupo destacado no modelo é composto por elementos de uma mesma categoria, ajudando a entender melhor o processo de negócio?</td>
            <td></td>
            <td></td>
            <td>x</td>
        </tr>
        <tr>
            <td>46</td>
            <td>Levando em consideração todas as combinações de eventos e portas apresentadas no modelo, podemos garantir que todos os cenários possíveis de execução do processo estão corretos?</td>
            <td>x</td>
            <td></td>
            <td></td>
        </tr>
        <tr>
            <td>47</td>
            <td>Existe alguma inconsistência entre os elementos do modelo? Por exemplo, qualquer subseqüência de atividades contradiz outra subseqüência ou mesmo algum gateway do modelo de gateway contradiz outro?</td>
            <td></td>
            <td>x</td>
            <td></td>
        </tr>
        <tr>
            <td>48</td>
            <td>Existe uma correlação clara entre o elemento do modelo de processo em um nível inferior de abstração e outro modelo que descreve o mesmo processo em um nível superior de abstração?</td>
            <td></td>
            <td></td>
            <td>x</td>
        </tr>
<tr>
<th colspan=5>Grupo de Verificação de Objetos de Dados</th>
</tr>
        <tr>
            <td>49</td>
            <td>Todos os objetos de dados no modelo fazem parte do processo de negócio? Eles estão claramente descritos sem informações desnecessárias / redundantes?</td>
            <td>x</td>
            <td></td>
            <td></td>
        </tr>
        <tr>
            <td>50</td>
            <td>Existe algum objeto de dados faltando no modelo?</td>
            <td></td>
            <td>x</td>
            <td></td>
        </tr>
        <tr>
            <td>51</td>
            <td>Todos os objetos de dados representados no modelo são gerados, consultados ou modificados pelas atividades a eles associadas? As direções das setas em tais associações representam corretamente tais comportamentos?</td>
            <td>x</td>
            <td></td>
            <td></td>
        </tr>
        <tr>
            <td>52</td>
            <td>É possível entender claramente cada propriedade / estado do objeto de dados? Não há informações desnecessárias ou redundantes em tais descrições?</td>
            <td>x</td>
            <td></td>
            <td></td>
        </tr>
        <tr>
            <td>53</td>
            <td>Existe alguma propriedade / estado do objeto de dados relevante omitido do modelo?</td>
            <td></td>
            <td>x</td>
            <td></td>
        </tr>
        <tr>
            <td>54</td>
            <td>Existem dois subfluxos semelhantes (ou mais) no modelo em que as propriedades / estados do objeto de dados divergem?</td>
            <td></td>
            <td></td>
            <td>x</td>
        </tr>
        <tr>
            <td>55</td>
            <td>Os possíveis cenários de execução do modelo sugerem alguma divergência com o estado / propriedade do objeto de dados?</td>
            <td></td>
            <td>x</td>
            <td></td>
        </tr>
    </tbody>
</table>