#Descrição do Auto Class

### Primeiramente, o Auto Class realiza uma segmentação da imagem. Nesta etapa da classificação é utilizado o algoritmo de segmentação "i. segment" implementado no SIG GRASS 7. O i. segment agrupa pixels com valores de nível de cinza semelhantes em uma mesma área/região. Os parâmetros mais importantes neste algoritmo e que devem ser informados pelo usuário são o threshold e o minsize. O threshold varia entre 0 a 1, sendo que quando o threshold é definido como 0 somente serão agrupados segmentos iguais. Para threshold com valor igual a 1 todos os segmentos serão agrupados.
O parâmetro minsize define o número mínimo de pixels em um agrupamento. Sendo que como resultado final a partir deste ### 
parâmetro pequenos segmentos serão agrupados com o seu melhor vizinho (para maiores detalhes consulte: http://grass.osgeo.org/grass70/manuals/i.segment.html). 
Posteriormente ao processo de segmentação são extraídos os valores de média e desvio padrão para cada segmento em cada uma das bandas da imagem previamente importada. Na seqüência é criada uma tabela com esses valores estatísticos e a tabela é exportada diretamente para o programa R. Nesta etapa é utilizada a função Kmeans do pacote Foreign do programa R que tem como função agrupar os segmentos em classes de acordo com os valores estatísticos e o número de classes definido pelo usuário.

