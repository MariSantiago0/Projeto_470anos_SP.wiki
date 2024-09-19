# Scritps principais do jogo
O jogo possui uma variedade de scripts, mas alguns foram utilizados em todas as fases

## Script de movimento do personagem
Nele é controlado os valores da posição (utilizando character controller) e rotação do personagem, junto com as diversas animações e sons dos passos.

### Movimentação

```C#

private void Movimentacao(){
        if(!emAreaDeFala){ // Faz com que o personagem nao se mova em areas de dialogo
            if(naAgua){ // Se o personagem estiver em algum local com a tag agua, executara esse comando
                velocidade = 4f;
                somPassos.SetActive(false);
                somCorrendo.SetActive(false);
            }
            else{
                somAndandoAgua.SetActive(false);
            }

            MovimentoAndando();
            MovimentoCorrendo();
        }
        else{
            anim.SetInteger("transition", 0);
            DesativarSomPassos();
            if(controller.isGrounded){
                velocidade = 0;
            }
        }

        moveDirection = new Vector3(Input.GetAxis("Horizontal"), 0, Input.GetAxis("Vertical")); // Pega as os valores de movimentoa atraves das teclas W, A, S ,D, sendo A e D horizontal, W e S vertical
        moveDirection = camera.TransformDirection(moveDirection); // Move o jogador na direcao da camera
}

    private void MovimentoAndando(){
        if(Input.GetKey(KeyCode.W) || Input.GetKey(KeyCode.S) || Input.GetKey(KeyCode.A) || Input.GetKey(KeyCode.D)){ // Atribuindo animações e sons de passos ao clicar nas teclas de movimento
            anim.SetInteger("transition", 1);
            if(!naAgua){
                somPassos.SetActive(true);
                velocidade = veloAndando;
            }
            else{
                somAndandoAgua.SetActive(true);
            }
        }
        else{
            anim.SetInteger("transition", 0);
            somPassos.SetActive(false);
            somAndandoAgua.SetActive(false);
        }
}
private void MovimentoCorrendo(){
        if(Input.GetKey(KeyCode.W) && Input.GetKey(KeyCode.LeftShift) || Input.GetKey(KeyCode.S) && Input.GetKey(KeyCode.LeftShift) || Input.GetKey(KeyCode.A) && Input.GetKey(KeyCode.LeftShift) || Input.GetKey(KeyCode.D) && Input.GetKey(KeyCode.LeftShift)){ // atribuindo animação e som correndo
            anim.SetInteger("transition", 2);
            somCorrendo.SetActive(true);       
            if(!naAgua){
                somPassos.SetActive(false);
                velocidade = veloCorrendo;
            }
            else{
                somAndandoAgua.SetActive(true);
            }
        }
        else{
            somCorrendo.SetActive(false);
        }
}

```
A movimentação e suas animações acontecem com as telcas W, A, S, D. Se o shift for segurado junto com as teclas de movimentação, a velocidade e a animação é alterada.
O personagem se move na direção que a camera é apontada.

### Rotação

```C#

private void Rotacao(){
        // Rotaciona o personagem 100% para a direcao da tecla apertada
        if (Input.GetKey(KeyCode.A))
        {
            Quaternion targetRotation = transform.rotation * Quaternion.Euler(0, -rotationSpeed, 0);
            transform.rotation = Quaternion.Slerp(transform.rotation, targetRotation, Time.deltaTime);
        }
        else if(Input.GetKey(KeyCode.D)){
            Quaternion targetRotation = transform.rotation * Quaternion.Euler(0, rotationSpeed, 0);
            transform.rotation = Quaternion.Slerp(transform.rotation, targetRotation, Time.deltaTime);
        }
    }

```

A rotação acontece com o movimento do mouse, onde move a camera do personagem nos eixos X e Y. o código rotaciona o personagem nas direções das teclas apertadas.

### Gravidade

```C#

private void Gravidade(){
        if (controller.isGrounded) // Verifica se o personagem esta no chao
        {
            velocidadeVertical = 0f;

            if(!pulou && Input.GetKey(KeyCode.Space)){
                StartCoroutine(Pulo());
                pulou = true;
            } // Atribui a mecanica de pulo

            if(velocidadeVertical <= 0){
                anim.SetBool("pulando", false);
            }
        }
        else
        {
            // Aplica a gravidade no personagem
            velocidadeVertical -= gravidade * Time.deltaTime;
        }
    }

    IEnumerator Pulo(){
        velocidadeVertical = 2f;
        anim.SetBool("pulando", true);

        yield return new WaitForSeconds(1f);

        pulou = false;
    }

```

A gravidade mexe com a posição Y do personagem, fazendo com que ele tenha velocidade de queda e não fique estático no ar.
Ao clicar "Espaço" o pulo é executado, que é o aumento do valor da posição Y.

## Script de dialogos
Os diálogos estão muito presentes em nosso jogo, eles são definidos em uma lista junto com os elementos dos personagens que aparecerão na hora da fala, que são seu nome e imagem.
Eles são controlados através de uma coroutine, onde se inicia com uma animação para aparecer os textos, e após 2 segundos, a fala pode ser passado ao clicar com a tecla de espaço.
Ao fim da fala, aparece uma animação dos elementos sumindo.
O player não consegue se mover ao estar em um dialogo.

### Código

```C#
public string[] dialogo;
public Animator[] animarElementos;

```
Declaração das listas públicas que foram alteradas no editor da unity.

```C#
IEnumerator ExibirDialogo()
    {
        for (int i = 0; i < dialogo.Length; i++)
        {
            falas.text = dialogo[i];
            transicaoFalas.SetInteger("transition", 1);
            animarElementos[i].SetInteger("transition", 1);

            yield return new WaitForSeconds(2f); // Tempo para exibir a fala

            yield return new WaitUntil(() => Input.GetKeyDown(KeyCode.Space)); // Espera até que o jogador pressione a tecla Espaço

            transicaoFalas.SetInteger("transition", 2);
            animarElementos[i].SetInteger("transition", 2);

            yield return new WaitForSeconds(1f); // Tempo para transição entre as falas
        }

        ElementosFalas.SetActive(false);
        gameObject.SetActive(false);
        inicioDialogo = false;
        tempoIniciarFala = 0f;
        movimentoPerso.emAreaDeFala = false;
        fimDialogo = true;
    }
``` 

## Script de Pausar
Esse script é responsável por pausar o jogo. Ao clicar com a tecla "Esc", abre uma tela, o cursor fica ativo e o Time.timeScale (código responsável pelo controle de tempo) se iguala a 0, tudo fica parado.
Na tela que abre, possui os botões de retomar (despausa o jogo), reiniciar (volta a fase do começo) e voltar para o menu.

![telaPause](https://github.com/user-attachments/assets/224e1784-d8e9-441b-84a0-29ca164abd37)

Nela também tem uma opção de volume, que é manipulada através de um slider. O volume é modificado através de um código chamado AudioListener.volume, os valores dele são igualados aos valores do slider.

```C#

void Start()
    {
        if(AudioListener.volume == 0){
            AudioListener.volume = 1;
        }
        else{
            volumeJogo.value = AudioListener.volume;
        } // AudioListener e o volume geral do jogo, aqui foi igualado ao slider que esta sendo utilizado para determinar seu valor
    }

    // Update is called once per frame
    void Update()
    {
        if(!perdendo){
            AudioListener.volume = volumeJogo.value; // Determinando volume atráves do slider

            if(pausado){
                if(Input.GetKeyDown(KeyCode.Escape)){
                    Despausar();
                }
            }
            else{
                if(Input.GetKeyDown(KeyCode.Escape)){
                    PauseJogo();
                }
            }
        }
    }

    void PauseJogo()
    {
        movePerso.pausado = true;
        pausado = true;
        pauseMenu.SetActive(true);
        Time.timeScale = 0; // Responsável por deixar o tempo do jogo parado (= a 0);
        Cursor.lockState = CursorLockMode.None;
    }

    public void Despausar()
    {
        movePerso.pausado = false;
        pausado = false;
        pauseMenu.SetActive(false);
        Time.timeScale = 1; // Deixa o jogo no tempo normal (= a 1);
        Cursor.lockState = CursorLockMode.Locked;
    }

```

## Script de transição
É um código simples que mexe com o controle de animação de uma tela preta no canvas, responsável pela transição no inicio de todas as fases.

```C#

public GameObject tela;
    public Animator telaTransicao;
    
    // Start is called before the first frame update
    void Start()
    {
        AudioListener.volume = 1;
        StartCoroutine(tempoTransicaoDaTela());
    }

    IEnumerator tempoTransicaoDaTela(){
        telaTransicao.SetInteger("transition", 1);

        yield return new WaitForSeconds(2f);

        tela.SetActive(false);
    }

```