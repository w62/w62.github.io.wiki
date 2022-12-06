Welcome to the w62.github.io wiki!

This wiki serves as some sorts of non-sense doodles of various stuffs.

[GitHub Action for deploying mdbook websites](https://github.com/marketplace/actions/mdbook-action)


[dev-guides](https://cs4118.github.io/dev-guides/)

[OSTEP](https://pages.cs.wisc.edu/~remzi/OSTEP/)
[make-kpkg is (being) retired](https://unix.stackexchange.com/questions/238469/difference-between-make-kpkg-and-make-deb-pkg)


## My prompt

```
bash PS1
export PS1='\[\033[1;34m\]\n\D{}\n[VM \u@\H:$(pwd)]\n:P > \[\033[00m\]'

export PS1='\[\033[1;34m\]\n\D{%d-%m-%Y %H:%M:%S %Z} 👉 # 👈  🫵 \l \n[VM \u@\H:$(pwd)]\n:P > \[\033[00m\]'

zsh PS1
export PS1=$'\n%n@%m %T %D{%H:%M %a %d-%b-%Y %Z} %d\n> '
```

[The time and date prompts in %D{}](https://docs.python.org/3/library/datetime.html#strftime-and-strptime-behavior)

[Kernel things](Kernel-things)



```mermaid
    graph TD;
        A-->B;
        A-->C;
        B-->D;
        C-->D;
```

```mermaid
erDiagram
    CUSTOMER ||--o{ ORDER : places
    ORDER ||--|{ LINE-ITEM : contains
    CUSTOMER }|..|{ DELIVERY-ADDRESS : uses

```


```mermaid
classDiagram
Class01 <|-- AveryLongClass : Cool
Class03 *-- Class04
Class05 o-- Class06
Class07 .. Class08
Class09 --> C2 : Where am i?
Class09 --* C3
Class09 --|> Class07
Class07 : equals()
Class07 : Object[] elementData
Class01 : size()
Class01 : int chimp
Class01 : int gorilla
Class08 <--> C2: Cool label

```


```rust
fn main() {
    let _immutable_binding = 1;
    let mut mutable_binding = 1;

    println!("Before mutation: {}", mutable_binding);

    // Ok
    mutable_binding += 1;

    println!("After mutation: {}", mutable_binding);

    // Error!
    _immutable_binding += 1;
    // FIXME ^ Comment out this line
}
```
