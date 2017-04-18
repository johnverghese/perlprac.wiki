set expandtab

set autoindent

set wrap

set softtabstop=4



set shiftwidth=4



set tabstop=4



set number

set numberwidth=3

set noruler



set hlsearch

set incsearch



set statusline=%<%f%h%m%r%=%b\ 0x%B\ \ %l,%c%V\ %P



set backspace=indent,eol,start



"Window Mgmt  -----------------------------------{{{

set splitright

set splitbelow

nnoremap <C-J> <C-W><C-J>

nnoremap <C-K> <C-W><C-K>

nnoremap <C-H> <C-W><C-H>


nnoremap <C-H> <C-W><C-H>

nnoremap <C-L> <C-W><C-L>

"}}}

syntax on

colorscheme desert



let mapleader = ","

" Return to normal mode

" used this mapping because almost never will a character

" follow a semicolon

inoremap ;j <esc>

" disable escape for training

inoremap <esc> <nop>

inoremap <Left> <nop>

inoremap <Right> <Nop>

inoremap <c-u> <esc>bveUi



noremap <Leader>- ddp

noremap <Leader>_ DDKP

nnoremap H 0

nnoremap L $

nnoremap J H

nnoremap K L

nnoremap <c-u> bveU

" open up vimrc in 3 keystrokes


nnoremap <Leader>ev :vsplit $MYVIMRC<cr>

" source vimrc

nnoremap <Leader>.v :source $MYVIMRC<cr>

" wrap current word in single quotes

nnoremap <Leader>' viW<esc>a'<esc>Bi'<esc>lEl

" wrap current word in double quotes

nnoremap <Leader>" viW<esc>a"<esc>Bi"<esc>lEl

"open most recent buffer to the right or below

nnoremap <Leader>o :execute ":rightbelow vsplit " . bufname("#")<cr>

"highlight trailing whitespace, use match none to clear

nnoremap <Leader>w :execute "match Error /\\v\\s+$/"<cr>

"very magic search

nnoremap / /\v

"clear search highlight

nnoremap <Leader>c :noh<cr>

"make recursive fold/unfold the default

nnoremap za zA



"clear all settings

"this needs to be wrapped in an autocmd I think -- see Steve Losh

function Notjohn()

    mapclear

    mapclear!

endfunction



"In Next Parentheses

onoremap in( :<c-u>normal! f(vi(<cr>

"In Last parentheses

onoremap il( :<c-u>normal! F)vi(<cr>

onoremap in{ :<c-u>normal! f{vi{<cr>

onoremap il{ :<c-u>normal! F}vi{<cr>



vnoremap '' v`<i'<esc>`>a'<esc>v



"expand jjv

iabbrev jjv John Jacob Verghese



" FileType settings  ---------------------------------------- {{{

" Javascript file settings ---------------------------------- {{{

augroup filetype_javascript

    autocmd!

    autocmd FileType javascript nnoremap <buffer> <localleader>c I//<esc>

    autocmd FileType javascript set nowrap

augroup END

" }}}



" Python file settings ---------------------------------- {{{

augroup filetype_python

    autocmd!
    autocmd FileType python let maplocalleader="\\"

    autocmd FileType python nnoremap <buffer> <localleader>c I#<esc>

    autocmd FileType python setlocal foldmethod=indent

augroup END

" }}}



" HTML file settings ---------------------------------- {{{

augroup filetype_html

    autocmd!

    autocmd FileType html nnoremap <buffer> <localleader>c I<!--<return>--><esc>kA

    autocmd FileType javascript set nowrap

augroup END

" }}}



" Markdown file settings ---------------------------------- {{{

augroup filetype_markdown

    autocmd!

    autocmd FileType markdown onoremap ah :<c-u>execute "normal! ?^=\\{3,}\\\|-\\{3,}$\r:nohlsearch\rg_vk0"<return>

    autocmd Filetype markdown onoremap ih :<c-u>execute "normal! ?^=\\{3,}\\\|-\\{3,}$\r:nohlsearch\rkvg_"<cr>

    autocmd Filetype markdown nnoremap <localleader>bq 0i     ><esc>

augroup END

" }}}



" Vimscript file settings ---------------------------------- {{{

augroup filetype_vim

    autocmd!

    autocmd FileType vim setlocal foldmethod=marker

augroup END

" }}}

" }}}

