# Desenvolvimento Fase 3 no Unity
<p>Cena feita por Cauã Silva Moreira Santos e Davi dos Santos Nascimento 3°Jogos Digitais</p>

[Repositório com o arquivo da cena](https://github.com/CauaSilva28/Cena-Teatro-ProjetoSP)

## Vídeo da execução do projeto
<a href="https://youtu.be/mSZcZvXiMyw">Vídeo execução da cena</a>

## Objetivo da cena
<p>Essa é uma fase bem focada no diálogo, o objetivo dela é o jogador explorar o teatro em busca de uma rã criminosa. Nele terá diversas rãs diferentes, mas só completará se encontrar a certa.</p>

## Mecânicas e objetos utilizados
<p>A cena possui mecânicas de movimentação, rotação, diálogos e captura de inimigos, além de diversas animações que contribuem para o bom desenvolvimento. Os objetos presente na cena foram inteiramente modelados no blender.</p>

### Movimentação

```C#
if(!emAreaDeFala){
            velocidade = 5f;
            //Movimentação-------------------------------
            if(Input.GetKey(KeyCode.W) || Input.GetKey(KeyCode.S)){
                anim.SetInteger("transition", 1);
                somPassos.SetActive(true);
            }
            else{
                anim.SetInteger("transition", 0);
                somPassos.SetActive(false);
            }
        }
        else{
            anim.SetInteger("transition", 0);
            somPassos.SetActive(false);
            velocidade = 0;
        }

        moveDirection = new Vector3(0, 0, Input.GetAxis("Vertical")) * velocidade;
        moveDirection = transform.TransformDirection(moveDirection);

        //Gravidade-----------------------------
        if (controller.isGrounded)
        {
            velocidadeVertical = 0f; // Reseta a velocidade vertical se estiver no chão
        }
        else
        {
            velocidadeVertical -= gravidade * Time.deltaTime; // Aplica a gravidade
        }

        moveDirection.y = velocidadeVertical;
        //FIM Gravidade-----------------------------
    
        controller.Move(moveDirection * Time.deltaTime);
        
        Vector3 posicaoAtual = transform.position;

        if (posicaoAtual.y > 9.85f)
        {
            posicaoAtual.y = 9.85f;
            transform.position = posicaoAtual;
        }
        //FIM Movimentação-------------------------------
```

<p>O código é inicado com uma condição que verifica se o personagem está em uma área de diálogo, incapacitando-o de se mover se estiver.</p>
<p>Logo em seguida são códigos responsáveis pelas animações do personagem tornando uma movimentação mais dinâmica. Para fazer andar com o código, é necessário atribuir um character controller ao objeto na cena. Esse character controller remove a gravidade do objeto, por isso é necessário atruibui-lá em forma de código. O personagem se movimenta apenas na vertical, utilizando as teclas "W" e "S".</p>

### Rotação

```C#
//Rotação-------------------------------
        if (Input.GetKey(KeyCode.A))
        {
            Quaternion targetRotation = transform.rotation * Quaternion.Euler(0, -rotationSpeed, 0);
            transform.rotation = Quaternion.Slerp(transform.rotation, targetRotation, Time.deltaTime);
        }
        else if(Input.GetKey(KeyCode.D)){
            Quaternion targetRotation = transform.rotation * Quaternion.Euler(0, rotationSpeed, 0);
            transform.rotation = Quaternion.Slerp(transform.rotation, targetRotation, Time.deltaTime);
        }
        //FIM Rotação-------------------------------
```

<p>A rotação acontece ao utilizar as teclas "A" E "D", permitndo que o personagem vire para a direita e esquerda (horizontalmente).</p>

## Cenário
<p>Por conta da cena se passar dentro de um Teatro, utlizamos de algumas referências locais, como o Teatro de: para o melhor desenvolvimento da fase, e para a melhor representação de um cenário Brasileiro, assim, desenvolvemos o cenário com base no objetivo que a cena traria ao personagem e a gameplay imersiva do jogador</p>

<img src="img/Teatro3">

