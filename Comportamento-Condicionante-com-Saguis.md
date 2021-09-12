# Comportamento Condicionante com Saguis
O sagui-de-tufo-branco, sagui-do-nordeste, mico-estrela ou sagui-comum é uma espécie de macaco de pequeno porte originário do Nordeste brasileiro, atualmente é encontrado também em partes das regiões Sudeste e Norte. O objetivo deste projeto é a implementação de um programa em Python para 
o estudo de comportamentos por meio de vocalizações desses animais que poderão ser usadas como estímulos em experimentos que investiguem o processamento vocal. A fim de investigar o seu comportamento, uma caixa de condicionamento operante para saguis foi desenvolvida, projetada para apresentar estímulos
sonoros. Antes das sessões de treino, foram realizadas sessões de habituação. Nessas sessões, os animais foram treinados a entrar na caixa operante, onde tem acesso a pedaços de marshmallow que são colocados nas barras, no local de entrega da recompensa, e na parede da caixa adjacente a esses locais. Deste modo, dois tipos de treinamento foram realizados:
### Duas escolhas com repetição  
Nesta etapa do treinamento, duas barras são apresentadas de uma só vez após um dos estímulos sonoros (phee ou trill). Neste momento, os animais devem tocar na barra esquerda ao ouvirem o som phee e na direita ao ouvirem o som trill. Caso façam a escolha correta, recebem recompensa; caso façam a escolha incorreta, a luz da caixa é apagada por 5 segundos, e o mesmo som é tocado repetidamente, até que o animal acerte sua escolha. Esta é a etapa mais complexa do treinamento.
### Duas escolhas sem repetição
Após o animal ter uma porcentagem de acertos maior do que 62%, critério da aprendizagem definido com base na distribuição binomial para 60 tentativas (f (30, 50, 0.5) =0.04) ele é passado para a quarta e última etapa de treinamento. Esta etapa é similar à etapa anterior, mas a escolha do próximo estímulo sonoro após um erro é feita de maneira aleatória. Esta etapa é a comprovação de que o animal aprendeu a responder às contingências desejadas, comprovando assim a realização de uma discriminação de estímulos auditivos.

Com base nessa metodologia de aplicação, foi realizado a implementação de um programa código em Python que descreve os treinamentos condicionantes do animal conforme descritos.





