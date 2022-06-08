Essa página possui instruções para os seguintes objetivos:
- Configuração de funcionalidade, template abaixo:
    ```markdown
    ## Funcionalidade
    ### Sem plugins
    ### Com plugins
    ```
- Explicação de configurações

## Configuração desejada

Configurações que planejo fazer no vim (em ordem)

- [x] folding
    - [x] usar foldmark de markdown (#) semelhante ao org-mode
    - [x] teclas de atalho
- [x] reload vimrc
- [x] auto popup vim (plugin buga as vezes...)
- [x] spellcheck inglês e português
- [x] [plugins](vim/packages.md)
- [x] snippets
    - [x] trigger opcional
    - [ ] devem aparecer em popup ([ideia #1](https://vi.stackexchange.com/questions/7750/how-do-i-manage-and-remember-many-abbreviations-in-my-vimrc))
    - [x] labels com highlight
    - [x] labels com valores padrão
    - [x] identar corretamente
- [ ] [git (com e sem plugin)](vim/git.md)
    - [ ] não ser afetado ao salvar um arquivo no vim e alterar `^M`
    - [x] stage/unstage facilmente
    - [x] commit rápido
    - [x] stage um arquivo rápido
    - [x] diff de modifieds/stageds/untrackeds com a HEAD
    - [x] diff de merge conflicts
- [ ] netrw
    - [ ] copiar, mover, deletar, renomear um arquivo
    - [ ] copiar, mover, deletar, renomear multiplos arquivos
    - [ ] bookmarks
    - [ ] corrigir netrwtreelisting
- [x] renderizar emojis corretamente

## Aprender sobre o vim

Lista de comandos, teclas ou funcionalidades para aprender

- [ ] lvim, [:make](https://gist.github.com/ajh17/a8f5f194079818b99199) e [quickfix](http://vimdoc.sourceforge.net/htmldoc/quickfix.html#quickfix)
- [ ] lw, cw do quickfix
- [ ] go to definition (ctags)
- [ ] funcionamento de highlight e syntax
- [x] [comandos :diff](vim/diff.md)
- [x] Ver sobre spellcheck

## Vim como editor principal

Checklist de necessidades básicas/interessantes que o editor deve suprir

### MVP
- [x] [Leve e rápido](vim/leve-e-rapido.md)
- [x] [Instalável em Windows e diversas distros Linux](vim/install.md)
- [x] [Customizável (temas, highlights, shortcuts, comportamentos)](vim/rc.md)
- [x] [Configurável através de dotfiles](vim/dotfiles)
- [x] [Numerar linhas](vim/numero-linha.md)
- [x] [Detectar diferentes filetypes](vim/filetypes.md)
- [x] [Auto indentar e comando de indentação](vim/indent.md)
- [x] [Fuzzy finder](vim/fuzzy.md)
- [x] [Snippets](vim/snippets.md)
- [ ] [Linter](vim/linter.md)
- [x] [Intelisense (go to definition)](vim/intelisense.md)
- [x] [Autocomplete (variaveis usadas, metodos de classe da variavel)](vim/autocomplete.md)
- [x] [Integração com o git](vim/git.md)
- [x] [Criação de paineis](vim/split.md)
- [x] [Comentar e descomentar trecho ou linha](vim/comment.md)
- [ ] [Search e search/replace no arquivo](vim/search-replace.md)
- [ ] [Search em todo o projeto](vim/search-replace-project.md)
- [ ] [Criar, mover/renomear e deletar arquivos/diretórios](vim/diretorios.md)
- [x] [Atualizar se modificado em outro lugar](vim/atualizar-arquivo.md)

### Bonus
- [ ] Debug
- [x] Exibir output da execução do arquivo (ideal para scripts e tdd)
    - `:!php %` executa com php (ou qualquer outro interpretador) o arquivo atual
- [ ] Exibir output de trechos do arquivo (repl)
- [x] Ser acessível pelo terminal
- [x] Gravar macros de edição de texto
    - `qq` gravação até ser teclado `q`, para serem executadas com `@q`
- [x] [Suporte a emojis](vim/emojis)
- [x] [Spell check](vim/spell.md)

## Vim x Neovim
Lista de problemas em ambos editores

- [ ] Vim issues
    - [ ] Erro com colorscheme com `:source $MYVIMRC`
- [ ] Nvim Issues
    - [ ] Autopopup estranho/pequeno/feio e lento
        > Resolve com `set wildmode=list:full` mas exibe desnecessariamente todas opções
    - [x] Instalação no windows precisa do scoop
        > Vem zipado o qt para windows
    - [ ] Paste com <s-insert> não funciona (importante para colar `:comandos`)
    - [ ] Tilde (`~`) não aparece com `~` + `<espaço>`, ruim para `guw` e `gUw` ([issue](https://github.com/equalsraf/neovim-qt/issues/270))

## Funcionalidades

### Atualizar arquivo

```vim
" checar/atualizar quando o texto for modificado (por outro editor)
set autoread
au FocusGained,BufEnter * :silent!<space>!
```

### Autocomplete (popup)

#### Sem plugins

```vim
set wildmenu                " habilita menu
" https://vi.stackexchange.com/questions/5029/key-mapping-that-will-invoke-the-wildmenu
set wildcharm=<tab>         " char para chamar wildmenu de um map
set completeopt=menuone     " mostra menu de opções
set shortmess+=c            " remove mensagens inúteis do wildmenu
" origem das palavras do wildmenu:
"   - buffer corrente
"   - buffers escondidos
"   - dicinários
"   - de outras janelas (splits)
set complete=.,b,k,w
" tags no wildmenu afetam perf
" escolhe palavras do omnifunc de acordo com o filetype do buffer aberto
set omnifunc=syntaxcomplete#Complete    " <c-x><c-o>
" Não se esqueça de ignorar o arquivo de tags no projeto
" Para usar ctags o comando deve ser `ctags -R .` no terminal
" As tags vão aparecer com <c-x><c-o>
set tags=tags
```
### Comment

#### Sem plugins
```vim
" Créditos: https://stackoverflow.com/a/24046914
let s:comment_map = { 
            \   "javascript": '\/\/',
            \   "lua": '--',
            \   "python": '#',
            \ }

function! ToggleComment()
    if has_key(s:comment_map, &filetype)
        let comment_leader = s:comment_map[&filetype]
        if getline('.') =~ "^\\s*" . comment_leader . " " 
            " Uncomment the line
            execute "silent s/^\\(\\s*\\)" . comment_leader . " /\\1/"
        else 
            if getline('.') =~ "^\\s*" . comment_leader
                " Uncomment the line
                execute "silent s/^\\(\\s*\\)" . comment_leader . "/\\1/"
            else
                " Comment the line
                execute "silent s/^\\(\\s*\\)/\\1" . comment_leader . " /"
            end
        end
    end
endfunction
nnoremap gc :call ToggleComment()<cr>
vnoremap gc :call ToggleComment()<cr>
```

### Diff de arquivos

```vim
:vert diffsplit <file2>
" navegar com [c ]c
```
### Diretórios

<!--
- Sem plugins
 netrw
-->

### Dotfiles

- Manter as configurações em um arquivo é o ideal pois o mesmo pode ser versionado
- ``:version`` exibe a sequencia de inicialização
- Com ``source "~/path/do/arquivo"`` é possível importar outras configurações (windows e linux)

- Linux
    - Vim
        1. `$VIM/vimrc`
        2. `~/.vimrc`
        3. `~/.vim/vimrc`
    - Gvim
        1. `$VIM/gvimrc`
        2. `~/.gvimrc`
- Windows
    - Vim
        1. `$VIM/vimrc`
        2. `~/_vimrc`
        3. `~/vimfiles/vimrc`
    - Gvim
        1. `$VIM/gvimrc`
        2. `%userprofile%\_gvimrc`
        3. `%userprofile%\vimfiles\gvimrc`

### Emojis no vim

```vim
if has("directx")
    " renderiza emojis, afeta perf
    " set renderoptions=type:directx,gamma:1.0,contrast:0.2,level:1.0,geom:1,renmode:5,taamode:1
    set renderoptions=type:directx,gamma:1.0,contrast:0.1,level:1.0,geom:1,renmode:5,taamode:1
    set emoji " ??? noemoji
endif
```

### Filetype

- vimrc
```vim
" Syntax de acordo com o tipo de arquivo
syntax on
" carrega específicações de plugins
filetype plugin indent on
```
### Fuzzy finder

#### Sem plugins
```vim
" buffers
:ls
:bn
:bp
:b <numero do buffer>
:b #
:b <c-d>
" THANKS: https://gist.github.com/csswizardry/9a33342dace4786a9fee35c73fa5deeb
" baixa perf
:e */**/vim|<tab>
"THANKS: http://ellengummesson.com/blog/2015/08/01/dropping-ctrlp-and-other-vim-plugins/
" ignorar pastas no wildignore
set wildignore+=**/.git/** 
set wildignore+=**/node_modules/** 
set wildignore+=**/android/** 
set wildignore+=**/ios/** 
set wildignore+=**/vendor/** 
set wildignore+=**/_site/** 
set wildignore+=**/vendor/** 
" https://vi.stackexchange.com/questions/11644/ignore-folders-when-performing-find-command
" baixa perf
:set path+=**
:find <arquivo>
```

Maps:

```vim
nnoremap <leader>a :argadd <c-r>=fnameescape(expand('%:p:h'))<cr>/*<C-d>
" THANKS: https://www.vi-improved.org/recommendations/
```

#### Com plugins

- [ctrlp](https://github.com/ctrlpvim/ctrlp.vim)

### Git

#### Stage e commit rápido em um arquivo

##### Sem plugins
```vim
:!git add %
:!git commit
```

##### Com plugin

[fugitive](https://github.com/tpope/vim-fugitive)
```vim
:Gw
:Gcommit
```

#### Mostrar todos os arquivos modificados

##### Sem plugins
```vim
:!git status -s
```
##### Com plugin

[fugitive](https://github.com/tpope/vim-fugitive)
```vim
:G
```

#### Commitar, Stage ou unstage rapidamente em vários arquivos

##### Sem plugins
<!-- TODO -->
```vim
```
##### Com plugins
[fugitive](https://github.com/tpope/vim-fugitive)
```vim
:G
" escolher arquivo (navegação com ')' e '(')
"   - (hifen) toggle stage um arquivo
"   = (igual) toggle inline diff
" commit comum
cc
" commit ammend editando a mensagem
ca
" commit ammend sem editar a mensagem
ce
```

#### Comparar alterações, add ou remover elas rapidamente

##### Sem plugins
<!-- TODO -->
```vim
```
##### Com plugins

- [fugitive](https://github.com/tpope/vim-fugitive)

- Método 1: Atraves do Gstatus com inline diff
```vim
:G
" escolher arquivo (navegação com ')' e '(')
" exibir inline diff com = (igual)
" stagear trecho de código selecionando e apertando - (hifen)
" commit comum
cc
" commit ammend editando a mensagem
ca
" commit ammend sem editar a mensagem
ce
```

- Método 2: Atraves do DiffSplit
```vim
" THANKS: https://vi.stackexchange.com/questions/10368/git-fugitive-how-to-git-add-a-visually-selected-chunk-of-code
" THANKS: https://vi.stackexchange.com/a/10370/28875
" THANKS: http://vimcasts.org/episodes/fugitive-vim-working-with-the-git-index/
" Duas formas de abrir a split:
" PRIMEIRA:
"   - Abrir Gstatus
:G
"   - escolher arquivo (navegação com ')' e '(')
"   - abrir diffplit com dv
"       - OBS: O cursor vai para o arquivo work (mais detalhes a frente)
"       - OBS2: O unstage parcial só pode ser feito desse método
"
"
" SEGUNDA:
"   - Abrir arquivo
"   - Usar o comando de split"
"       - OBS: O cursor vai para o arquivo index (mais detalhes a frente)
:GdiffSplit
" 1. O arquivo aberto aberto a esquerda é o "index" e a direita o "work"
"   - index: estado do arquivo commitado, antes das alterações, as modificações
"       deste arquivo que serão commitadas (precisa ser salvo a cada modificação)
"   - arquivo sendo modificado e posteriormente commitado
"
" 2. Dependendo de onde estiver o cursor os comandos para adicionar ou remover
" invertem, pois eles "mudam de contexto". 
"
" 3. Os comandos são:
"   - :diffget ou do (do não pode ser usado em modo visual): COPIA/PEGA o trecho 
"       respectivo de código do outro buffer
"   - :diffput ou dp (dp não pode ser usado em modo visual): COLA/ENVIA o trecho
"       respectivo de código do outro buffer
"
" 4. Contextos explicados:
"   - cursor no index:
"       :diffget stage o texto pego
"       :diffput desfaz o texto enviado (PERIGOSO!)
"   - cursor no work:
"       :diffget desfaz o texto pego (PERIGOSO!) 
"       :diffput stage o texto enviado
"
" 5. MEU fluxo favorito:
"   - :G
"   - dv
"   - <c-w>h
"   - :diffget para add ou :diffput para remover
"   - ZZ (:wq)
"
"
" OBS: talvez seja necessário :diffupdate para atualizar highlight do diff
" commitar com :Gcommit ou no :G com cc, ca ou ce
```

#### Resolver conflitos

##### Sem plugins
<!-- TODO vimdiff -->
```vim
```

##### Com plugins

[fugitive](https://github.com/tpope/vim-fugitive)
```vim
" THANKS: http://vimcasts.org/episodes/fugitive-vim-working-with-the-git-index/
"   - :G
"   - dv
"   - usar na janela do meio :diffget <numero-buffer-da-direita-ou-esquerda>
"   - ZZ (:wq)
"
"
" OBS: [c ]c navega entre as modificações
```

#### Mostrar pontos de alterações no arquivo
##### Sem plugins
<!-- TODO -->
```vim
```
##### Com plugin

[GitGutter](https://github.com/airblade/vim-gitgutter)
```vim
:GitGutterToggle
```

#### Stage dos hunks
##### Sem plugins
<!-- TODO -->
```vim
```
##### Com plugin

[GitGutter](https://github.com/airblade/vim-gitgutter)
```vim
<leader>hs
```

#### Blame
##### Sem plugins
<!-- TODO -->
```vim
```
##### Com plugin

[fugitive](https://github.com/tpope/vim-fugitive)
```vim
:Gblame
```
### Indentação

- vimrc

```vim
" permite usar <bs> mesmo indo contra auto-intent, eol e inicio da linha
" https://vi.stackexchange.com/questions/2162/why-doesnt-the-backspace-key-work-in-insert-mode
set backspace=indent,eol,start
" carrega ftplugin.vim e indent.vim do runtimepath (plugins)
filetype plugin indent on
" auto indentação
set autoindent
```

- Comandos
```vim
=
gg=G
```

### Instalação

- [Windows](https://www.vim.org/download.php#pc). Add no path (`C:\Program Files (x86)\Vim\vim82`) para acessar pelo terminal
- Ubuntu ``sudo apt-get install gvim vim -y``

### Intelisense (go to definition)

- Com ctags

> Para usar ctags o comando deve ser `ctags -R .`
- `:ts {word}` ou `g]` sobre a `word`
- `<c-]>` vai para definição da tag
    - `<c-]>` não funciona no teclado brasileiro ([issue](https://github.com/vim/vim/issues/1378)), a solução é mapear para `<c-\>`
- `<c-t>` volta antes do pulo da tag

### Leve e rápido

- Benchmark
```bash
vim --startuptime teste.txt teste.txt
```

### Linter

> Checagem e marcação de linha para erros e avisos
<!-- ale -->

<!-- syntax acusando erro, como no json só q pra php -->

<!-- " https://vim.fandom.com/wiki/Runtime_syntax_check_for_php -->
<!--  " Para usar o :make % e ver erro de syntax -->
<!--  au FileType php compiler php -->
<!--  au FileType php set errorformat=%m\ -->

### Números de linhas

- vimrc
```vim
set number
set relativenumber
```

- comandos
```vim
" Vai até a linha
:<numero>
```
### Packages

Todos de terceiros estão clonados em start ou opt pelo path:
- `~/vimfiles/pack/vendor/` no Windows
- `~/.vim/pack/vendor/` no Linux

Plugins próprios em:
- `~/vimfiles/pack/nenitf/` no Windows
- `~/.vim/pack/nenitf/` no Linux

> THANKS :https://vimhelp.org/repeat.txt.html#packages

- Documentação local

Para gerar as docs de cada pacote use `:helptags` do vim

```
vim -u NONE -c "helptags ~/dev/dotfiles/vim/doc" -c q
```

### Search e replace no projeto

#### Sem plugins

- Opção 1
``:call GitGrep()``
```vim
" Créditos: https://michaelheap.com/set-parent-git-directory-to-current-path-in-vim/
function! NN_SetGitDir()
    " Change working dir to the current file
    cd %:p:h
    " Set 'gitdir' to be the folder containing .git
    let gitdir=system("git rev-parse --show-toplevel")
    " See if the command output starts with 'fatal' (if it does, not in a git repo)
    let isnotgitdir=matchstr(gitdir, '^fatal:.*')
    " If it empty, there was no error. Let's cd
    if empty(isnotgitdir)
        cd `=gitdir`
    endif
endfunction
" Search/grep
" Créditos: https://www.commandlinefu.com/commands/view/12833/get-a-list-of-all-todofixme-tasks-left-to-be-done-in-your-project
fun! GitGrep()
    " Muda workdir
    call NN_SetGitDir()
    let grepword = input("Grep: ")
    exec "silent !git grep -EIn \"" . grepword . "\""
endfun
```

- Opção 2
``:call Grep()``
```vim
" Remove das sugestões arquivos/diretorios (lvimgrep tb)
set wildignore=node_modules/*
set wildignore+=dist/*
set wildignore+=vim/dicionarios/*,
set wildignore+=vendor/*
set wildignore+=_site/*
" Créditos: https://michaelheap.com/set-parent-git-directory-to-current-path-in-vim/
function! NN_SetGitDir()
    " Change working dir to the current file
    cd %:p:h
    " Set 'gitdir' to be the folder containing .git
    let gitdir=system("git rev-parse --show-toplevel")
    " See if the command output starts with 'fatal' (if it does, not in a git repo)
    let isnotgitdir=matchstr(gitdir, '^fatal:.*')
    " If it empty, there was no error. Let's cd
    if empty(isnotgitdir)
        cd `=gitdir`
    endif
endfunction
fun! Grep()
    " Muda workdir
    call NN_SetGitDir()
    let s:grepword = input("Grep: ")        
    exec "lvimgrep /" . s:grepword . "/j **"
    lopen
endfun
```
<!-- TODO qual a difderença com :vimgrep /pattern/ ** -->

<!-- https://stackoverflow.com/questions/20933836/what-is-the-difference-between-location-list-and-quickfix-list-in-vim
The location list is local to the current window so you can have as many location lists as windows: 30 windows? No problem, here are your 30 concurrent location lists.
The quickfix list is global so you can't have more than one available at a time. There are commands that allow you to replace the current quickfix list with a previous one but you can't have two concurrent quickfix lists.
Don't confuse the location/quickfix "lists" (the data structures) with the location/quickfix "windows" (the windows displaying the content of those data structures). The "windows" have similar behaviors but the "lists" don't. The difference is important because those windows are thankfully not the only ways to interact with those lists: there are many commands that allow us to move through those lists without opening the associated windows and knowing the difference between those lists is key to using those commands efficiently.
Hands-on illustrated example:
$ vim -O foo.txt bar.txt
    Do :lvim foo % in foo.txt to create a location list for the window containing foo.txt.
    Do :lne a few times to jump to a few foo in foo.txt.
    Focus on bar.txt and do :lne. What happens?
    Now, do :lvim bar % in bar.txt to create a location list for the window containing bar.txt.
    Do :lne a few times. What matches do you jump to? In which buffer? In which window?
    Switch to the other window and do :lne a few times. What happens?
    Switch again to bar.txt. What does :lne do?
    Now, do :vim bar % in bar.txt to create a quickfix list.
    Do :cn a few times to jump to a few bar in bar.txt.
    Now, focus on foo.txt, what does :cn do?
The location you jump to with :lne depends on the window you are in but the error you jump to with :cn is always the same (until you replace the current quickfix list with another one).
Both lists have relatively clear roles IMO: the quickfix list (and thus the quickfix window) is usually and quite logically devoted to errors and the location list seems (to me) fit for search.
    
    More generally: The quickfix list is best when your search or compile involves multiple files, the location list best when only a single file is involved. – Trebor Rude Aug 29 '14 at 17:40
    In particular, if you launch vim with -q errors.txt, after putting compile errors in errors.txt (i.e. gcc -Wall *.c >errors.txt 2>&1), vim will populate the quickfix list from the list of compile errors, which is very handy. – Kevin Dec 11 '14 at 14:47
-->

#### Com plugins

[fugitive](https://github.com/tpope/vim-fugitive)
```vim
:Ggrep <word> | cw
```

[vim-grepper](https://github.com/mhinz/vim-grepper)
```vim
:Grepper -tool ag<CR><word>
:Grepper -tool ag -side<CR><word>
```

### Search e replace

#### Sem plugins

```vim
/pattern
:ilist palavra
:lvimgrep /^"#/ % | lw
```
### Snippets
Invocação de trechos de códigos

#### Sem plugins (iabbr)

Abreviações (`:iabbr`) permitem salvar "alias" para textos no insert mode
```vim
au FileType javascript iabbrev <buffer> fun; function(){<cr>}<esc>kf(i
```
- Prós:
    - Simples
    - Alta perf
- Cons:
    - Difícil de manter por misturar quebra de linha
- Uso ideal:
    - Copiar trechos curtos que exijam processamento. Como: ``:iabbrev mdy <c-r>=strftime("%B %d, %Y")<CR>``

#### Sem plugins (iabbr + Skeleton)
```vim
au FileType javascript iabbrev <buffer> fun; <esc>:r ~/dev/dotfiles/vim/snippets/function.js<cr>kdd
```
- Prós:
    - Snippets separados por arquivos (manutenção melhor)
- Cons:
    - Não mantêm indentação
- Uso ideal:
    - Copiar bloco grande de código, indentar com `=G`

### Abreviações + trigger `<c-tab>` + Skeleton + JumpTag (`<++>`)
```vim
highlight link NeniTagJump DiffAdd
match NeniTagJump /<++>/
function! JumpToTag()
    " search retorna a linha onde o parametro foi encontrado
    if search("<++>",'nw') > 0
        " posiciona o cursor sob o padrão da marcação
        call search("<++>",'w')
        " Caso a marcação esteja na ultima coluna da linha, o :startinsert
        " recua uma coluna a mais. Como seria muito complexo calcular essa
        " situação, é mais fácil entrar no modo de insert e apagar o numero
        " de letras (4 para <++>)
        call feedkeys("i\<del>\<del>\<del>\<del>")
    endif
endfun
inoremap <c-tab> <esc>:call JumpToTag()<cr>
nnoremap <c-tab> <esc>:call JumpToTag()<cr>
" Cancela autotrigger snippet com qualquer "non-keyword"
" Créditos: https://stackoverflow.com/questions/36702371/understand-iabbrev-buffer-iff-ifleft
function! LeSnippet(root, file)
    let c = nr2char(getchar(0))
    if c == "\<tab>"
        " Assim que a função é chamada o modo é trocado do insert pro normal
        " deslocando o cursor para a direita. Caso não esteja na primeira
        " coluna, ele não se move, afetando a escolha entre i (insert) e a
        " (apend)
        if col(".") == 1
            " Coloca dois marcadores (§):
            " O primeiro demarca o final da linha [l1] (inicio do snippet) e o
            " segundo o inicio da ultima linha [l2] (final do snippet)
            execute "normal i§§"
        else
            " Coloca dois marcadores (§):
            " O primeiro demarca o final da linha [l1] (inicio do snippet) e o
            " segundo o inicio da ultima linha [l2] (final do snippet)
            execute "normal a§§"
        endif
        " Acessa entre os marcadores (§§) e da um enter para quebrar a linha.
        " O marcador preservará o espaço contido antes e depois do mesmo,
        " evitando que o J crie um espaço caso não precise ou unifique caso ja
        " exista
        execute "normal i\<cr>"
        " Marca l2 (mark s) e sobe para a linha inicial
        normal msk
        " Escreve o conteudo do snippet logo abaixo da linha inicial
        execute "read" . a:file
        " - Marca a primeira linha do snippet lido (mark d)
        " - Unifica l1 com a primeira do snippet
        " - Move para esquerda e apaga o espaço gerado pelo J e o marcador (§)
        " - Retorna à l2
        " - Unifica l2 com a ultima do snippet
        " - Apaga o espaço gerado pelo J e o marcador (§) restante mantendo o y
        " - Seleciona de l2 unificada até l1 unificada com o snippet e indenta
        normal mdkJh"_x"_x`skJ"_x"_xV`d=
        call JumpToTag()
    elseif c == "\<esc>"
        " a:root . c vai tornar recursiva a função.
        " É necessário colocar uma letra que não seja non-keyword para depois
        " apagá-la
        execute "normal a" . a:root . 'a'
        execute 'normal "_x'
    else
        " a:root . c vai tornar recursiva a função.
        " É necessário colocar uma letra que não seja non-keyword para depois
        " apagá-la
        execute "normal a" . a:root . '"_c' . c
        execute 'normal h"_x'
        startinsert
        call cursor( line('.'), col('.') + 1)
    endif
endfunction
function! CriaSnippet(root, good)
    execute "iabbr <buffer> " . a:root . " <esc>:call LeSnippet(\"" . a:root . "\", \"" . a:good . "\")<cr>"
endfunction
function! RegistraArraySnippets(snippet)
    for key in keys(a:snippet)
        execute CriaSnippet(key, a:snippet[key])
    endfor
endfunction
let s:snippetsDir = '~/dev/dotfiles/vim/snippets/'
let s:snippetsDirPHP = s:snippetsDir . 'php/'
let s:snippets_php_abbreviations = {
            \ 'for': s:snippetsDirPHP.'for.php',
            \ 'fore': s:snippetsDirPHP.'foreach.php',
            \ 'fun': s:snippetsDirPHP.'function.php',
            \ 'if': s:snippetsDirPHP.'if.php',
            \ '-': s:snippetsDirPHP.'private.php',
            \ '#': s:snippetsDirPHP.'protected.php',
            \ '+': s:snippetsDirPHP.'public.php',
            \ 't': s:snippetsDirPHP.'this.php',
            \ 'dd': s:snippetsDirPHP.'var_dump.php',
            \ 'e': s:snippetsDirPHP.'echo.php',
            \ }
let s:snippetsDirJS = s:snippetsDir . 'js/'
let s:snippets_js_abbreviations = {
            \ 'for': s:snippetsDirJS.'for.js',
            \ 'fun': s:snippetsDirJS.'function.js',
            \ 'if': s:snippetsDirJS.'if.js',
            \ 'log': s:snippetsDirJS.'log.js',
            \ }
let s:snippetsDirHTML = s:snippetsDir . 'html/'
let s:snippets_html_abbreviations = {
            \ 'div': s:snippetsDirHTML.'div.html',
            \ }
au FileType php call RegistraArraySnippets(s:snippets_php_abbreviations)
au FileType javascript call RegistraArraySnippets(s:snippets_js_abbreviations)
au FileType html call RegistraArraySnippets(s:snippets_js_abbreviations)
au FileType html call RegistraArraySnippets(s:snippets_html_abbreviations)
```
- Prós:
- Cons:
- Uso ideal:

<!-- TODO Abreviação + Trigger + <++> -->
#### Com plugins
- ultisnips

### Spell

- `]s` ir para a próxima palavra errada;
- `[s` voltar para a palavra errada anterior;
- `zg` adicionar a palavra sob o cursor ao dicionário;
- `zug` desfazer a adição;
- `z=` ver sugestões de correção para esta palavra;

```vim
let g:dotfiles_dir = "~/dev/dotfiles"
" lingua da checagem
" BR em capslock gera o aviso: Warning region not supported
set spelllang=pt_br
" local onde está o dicionário local de correções
" THANKS: 
"   - https://github.com/vim/vim/issues/1330
"   - https://extensions.openoffice.org/en/project/vero-brazilian-portuguese-spellchecking-dictionary-hyphenator
"   - https://github.com/vim/vim/files/655099/pt_BR.diff.zip
"   - https://github.com/mateusbraga/vim-spell-pt-br
"   - https://ndvo.wordpress.com/2013/06/05/corretor-ortografico-nativo-do-vim/
"   - https://www.dicas-l.com.br/arquivo/verificacao_ortografica_com_o_editor_vim.php
"   - https://www.vivaolinux.com.br/artigo/Corretor-Ortografico-no-Vim-Guia-definitivo
" no momento não tenho interesse em ficar versionando a adição de palavras
"execute "set rtp+=".g:dotfiles_dir."/vim/spell"
" arquivo que possui as adições do dicionário
" THANKS: https://stackoverflow.com/a/27979576/9881278
execute "set spellfile=".g:dotfiles_dir."/vim/spell/pt.utf-8.add"
" Highlight interessante
highlight SpellBad term=underline gui=undercurl guisp=Orange
```

### Splits

#### Sem plugins

```vim
" Criação
:sp             " abre o mesmo arquivo com divisão horizontal
:vsp            " abre o mesmo arquivo com divisão vertical
:sp <file>      " abre <file> horizontalmente
:vsp <file>     " abre <file> verticalmente
" Movimentação
<c-w>h " vai para a split da esquerda
<c-w>j " vai para a split de baixo
<c-w>k " vai para a split de cima
<c-w>l " vai para a split da direita
<c-w>w " vai para a próxima split
<c-w>W " vai para a split anterior
<c-w><c-r> " rotarionasplit
" Redimentionamento
<c-w>-  " diminui altura
<c-w>+  " aumenta altura
<c-w>_  " aumenta altura da split ao máximo"
<c-w><  " diminui largura
<c-w>>  " aumenta largura
<c-w>|  " Aumenta largura da split ao máximo
<c-w>=  " Reseta tamanhos das splits
:set winwidth=999  " ajusta dinamicamente a largura da split para a maior possível
:set winheight=999 " ajusta dinamicamente a altura da split para a maior possível
```

```vim
nnoremap    <c-h>       <c-w>h
nnoremap    <c-j>       <c-w>j
nnoremap    <c-k>       <c-w>k
nnoremap    <c-l>       <c-w>l
```

#### Com plugins

- Movimentação:
    - `-` e `<letra>` com [win-choosewin](https://github.com/t9md/vim-choosewin) 
- Criação:
    - `<c-v>` ou `<c-h>` no arquivo com [ctrlp](https://github.com/ctrlpvim/ctrlp.vim)
```vim
set splitbelow  " cria split horizontal abaixo
set splitright  " cria split vertical abaixo
```

## Dicas
- [Links (gist)](https://gist.github.com/romainl/4b9f139d2a8694612b924322de1025ce)
- [Vimways](https://vimways.org)
- [Cheat Sheet](https://vim.rtorr.com/lang/pt_br)
- [Vim tips (wiki fandom)](https://vim.fandom.com/wiki/Category:VimTip)
- [Vim uso (wiki fandom)](https://vim.fandom.com/wiki/Category:Usage  )
- [Substituição plugins (reddit)](https://www.reddit.com/r/vim/comments/7iy03o/you_aint_gonna_need_it_your_replacement_for/)
- [Links (reddit)](https://www.reddit.com/r/vim/comments/4dlacf/vim_essentials_articles_videos_ressources/)
- [Recomendações](https://www.vi-improved.org/recommendations/)
- [Vim snippets](https://vimrcfu.com/)
- [Dicas (Steve Losh)](https://stevelosh.com/blog/2010/09/coming-home-to-vim/)
- [Vimscript Hardway](https://learnvimscriptthehardway.stevelosh.com/)
- [Learn Vim (book)](https://github.com/iggredible/Learn-Vim)
- [Learn Vim the Smart Way](https://learnvim.irian.to/)
- [Vimbook](https://vimbook.gitbook.io/vimbook/)
- [VimParaNoobs](https://sedilson.github.io/vimparanoobs/index.html)
- [The patient vimmer](http://romainl.github.io/the-patient-vimmer/1.html)

## Configurações legais
- https://github.com/webpro/awesome-dotfiles
- https://github.com/tpope/tpope/blob/master/.vimrc
- https://github.com/freeo/dotfiles/blob/master/vimrc
- https://github.com/woliveiras/dotfiles/blob/master/bin/system-settings/.vimrc
- https://github.com/BrodieRobertson/dotfiles/blob/master/config/nvim/init.vim
- https://bitbucket.org/sjl/dotfiles/src/default/vim/vimrc
- https://github.com/amix/vimrc/
- https://github.com/nvie/vimrc/blob/master/vimrc
- https://github.com/LukeSmithxyz/voidrice
- https://github.com/filipedeschamps/dotfiles
- https://github.com/gbencke/dotfiles
- https://github.com/denysdovhan/dotfiles
- https://github.com/mathiasbynens/dotfiles
- https://github.com/webpro/dotfiles
