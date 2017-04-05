Primeiro verifica que a música não existe no repositorio. 
A forma mais fácil é ver a lista das músicas directamente aqui no gihub. Por exemplo vai à
pasta das músicas em Português: https://github.com/psalterio/repository/tree/master/songs/pt.
Outra possibilidade é fazer uma pesquisa diretamente no site http://www.psalterio.net/search

Ok, se de facto a música não existe então segue os seguintes passos:

1. verifica qual é o id da nova música a introduzir através deste link:  http://www.psalterio.net/workshop/tools/db/check_new_id.php

2. vai à pasta das músicas no github https://github.com/psalterio/repository/tree/master/songs
e seleciona a lingua da música que vais adicionar. "pt" para Portugues, "en" para Ingles, etc.

3. no topo da página, carrega no botão "**Create new file**" para adicionar um novo ficheiro.

4. escreve o nome do ficheiro. O nome é sempre o titulo da música com o id. Exemplo "hino_dos_rebentos_198.tex" (estamos a introduzir o id da música no fim do nome do ficheiro porque se houver músicas com titulos iguais - mesmo sendo differentes - evita-se um conflito, isto também serve para introduzir diferentes versões da mesma música)

5. abre uma nova "tab" no teu browser e abre o exemplo que está neste link https://github.com/psalterio/repository/blob/master/songs/template_simple.tex. Agora copia o conteúdo do exemplo para o novo ficheiro que criaste no passo anterior.

6. Agora vamos editar o novo ficheiro
   1. onde está "Title here" põe o titulo da nova música (exemplo: Jesus em Breve Virá)
   2. substitui o novo id 999 pelo id do passo 1.)
   3. adiciona o nome do autor da música e da letra (exemplo: music_by = {João André}), se nao souberes o nome dos autores deixa em branco
   4. só falta adicionar a letra e os acordes em cada secção correspondente (\beginverse ...
\endverse, \beginchorus ... \endchorus). Podes sempre ver um [exemplo de outra música](https://github.com/psalterio/repository/blob/master/songs/pt/a_paz_do_ceu_40.tex). Não faz mal se não tiveres os acordes agora, podemos sempre adicionar depois. 

10. Para salvar o ficheiro carrega no botão “**Commit new file**” se fores um colborador directo (podes ver a lista dos colaborares directos neste link https://github.com/psalterio/repository/network/members). Se não estás na lista dos colaboradores directos basta carregares no botão "**Propose new file**" e depois "**Pull Request**". Agora basta esperar que um dos colaboradores directos aprove o teu ficheiro. Se gostarias de ser um colaborador directo envia-nos um email com o teu github user para te adicionarmos à lista.

11. finalmente para propagar as actualizações do github para a base de dados é preciso correr este script http://www.psalterio.net/update

completo!

Se estiveres a corrigir várias musicas o melhor para ver os resultados quase imediatamente é abrir 3 “tabs” no browser: 

1. o link do github para editar a música online exemplo:
https://github.com/psalterio/repository/edit/master/songs/pt/hino_dos_rebentos_198.tex

2. o link para actualizar a base de dados
 http://www.psalterio.net/update

3. o site para ver a música onde estou a trabalhar
exemplo: http://www.psalterio.net/198