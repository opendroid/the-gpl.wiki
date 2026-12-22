# Functions

Work in progress. 

## defer func()
1. Defer: [evaluate arguments](https://play.golang.org/p/pKgBzlLAXMa)
1. Defer: [anon func captures x](https://play.golang.org/p/qb210FGKBzJ)
1. Defer: [start/end pattern](https://play.golang.org/p/LT0s3BEspM2)
1. Defer: [start/next/end pattern](https://play.golang.org/p/cWe9JKESx4k)
1. Caution: [Defer Third func never called](https://play.golang.org/p/POkRVazaZyl)

## Anonymous functions 
1. [Variable capture problem](https://play.golang.org/p/e77K_GfwNwS)
1. [Solution pattern 1](https://play.golang.org/p/av00hgIuNXL)
1. [Solution pattern 2](https://play.golang.org/p/a5G55hhWehH)

The capture problem is gone since Go 1.22: each loop iteration now has its own variable, so closures made in a loop see different values. It still happens in a module whose `go.mod` names Go 1.21 or earlier, and the Playground may run these snippets with the new rule. The [loop-variables drill](https://the-gpl.com/chapters/5#drill-loop-variables) runs the same program under both rules.

## Panic 
1. [Panic and print-stack](https://play.golang.org/p/ZEHY01w4zZM)
