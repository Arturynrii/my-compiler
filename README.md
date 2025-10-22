# my-compiler
Téma semestrálního projektu: Implementace překladače jazyka MiniC.
I want to create a small C-like language called MiniC that will have functions, structures, and function pointers. It will be a strongly typed and simplified version of C that compiles to LLVM IR and then to the Tiny86 backend. The main focus is on the correct implementation of types, function calls, and function pointers.
Projekt: MiniC — minimalistický jazyk inspirovaný jazykem C s podporou funkčních ukazatelů
Myšlenka projektu
MiniC je malý programovací jazyk inspirovaný syntaxí a principy jazyka C.
Cílem projektu je ukázat základní principy konstrukce překladače: lexikální a syntaktickou analýzu, typovou kontrolu, generování LLVM IR a kompilaci do cílové architektury Tiny86.

Na rozdíl od klasického C bude MiniC jednodušší a přísně typovaný, ale zachová nízkoúrovňové možnosti jako jsou ukazatele, struktury a funkce.
Zvláštní pozornost je věnována ukazatelům na funkce (function pointers) – v MiniC je možné funkce předávat jako argumenty, ukládat je do proměnných a volat je dynamicky.
To umožňuje demonstrovat práci s funkcemi jako s hodnotami a implementaci jednoduchého runtime chování.
Hlavní vlastnosti jazyka
Striktně typovaný jazyk s C-podobnou syntaxí.
Základní datové typy: int, bool, char, ptr.
Uživatel může definovat vlastní typy pomocí struct
Deklarace a volání funkcí, včetně ukazatelů na funkce (fn(int,int)->int).
Řídicí konstrukce: if, else, while, return.
Minimální runtime s funkcemi jako print_int, print_char.

Cíle projektu
Navrhnout a implementovat vlastní překladač pro jazyk MiniC.
Postupně implementovat jednotlivé fáze překladače:
Lexikální a syntaktická analýza (AST).
Sémantická analýza (typová kontrola, tabulky symbolů).
Generování LLVM IR.
Překlad LLVM IR do backendu Tiny86.
Vytvořit sadu testovacích programů a demonstrovat jejich překlad a spuštění.

Plán postupu
Fáze	Hlavní úkoly
1	Definice syntaxe, implementace lexeru a parseru
2	Vytvoření AST a typového systému
3	Generování LLVM IR pro výrazy a funkce
4	Podpora struct a ukazatelů na funkce
5	Integrace s Tiny86 a finální prezentace

Technické detaily
Implementační jazyk: C++17
Knihovny: LLVM API pro generování IR
Výstup: LLVM IR → Tiny86 assembler
Repozitář: GitHub (projekt s průběžnými verzemi a testy)
Očekávaný výsledek
Na konci projektu vznikne funkční překladač jazyka MiniC, který dokáže přeložit jednoduché C-podobné programy do LLVM IR a dále do kódu pro architekturu Tiny86.
Projekt demonstruje celý překladový řetězec i implementaci základních principů systémových jazyků – typů, struktur, ukazatelů a funkcí jako hodnot.
