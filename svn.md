    svn propset svn:ignore . -F svn_ignore.txt
`svn propedit svn:ignore .` - edytuje property w notatniku
`svn propedit svn:global-ignores .` - pozwala wyłączyć np. plik `obj` we wszystkich podkatalogach

W środku `svn:ignore` w kolejnych wierszach podaje się nazwy plików, mogą być z gwiazdkami.