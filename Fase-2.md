# Desenvolvimento Fase 2 no Unity
Cena feita por Cauã Silva Moreira Santos e Davi dos Santos Nascimento 3°Jogos Digitais

## Objetivo da cena
Nela o player tem que passar no modo furtivo, sem ser visto pelos policiais que estão espalhados pelo cenário. Porque na narrativa, o personagem esta sem o bilhete, mas precisa pegar o trem.

## Mecânicas e objetos utilizados
A mecânica principal da faze é a de visão e movimentação dos policiais. Eles possuem um spot light com uma cor verde e área especifica, se o player entrar nessa área, a luz fica vermelha e ele é pego, aparecendo a tela de derrota. Nessa tela tem os botões de reiniciar (inicia fase do começo) e voltar menu.

![telaDerrotaFase2](https://github.com/user-attachments/assets/7b1f16e5-08de-4b1c-bd77-7e8b718bdbeb)

As movimentações dos policias foram feitas através de animações.

```C#
    void Start()
    {
        if (enemySpotlight != null)
        {
            enemySpotlight.color = originalColor;
        }
    }

    void Update()
    {
        // Verifica se o jogador está dentro do alcance da visão do inimigo
        if (PlayerNaArea())
        {
            StartCoroutine(Derrota());
            // Muda a cor do Spot Light para vermelho
            enemySpotlight.color = alertColor;
        }
        else
        {
            // Volta a cor original do Spot Light
            enemySpotlight.color = originalColor;
        }
    }

    bool PlayerNaArea()
    {
         // Calcula a direção do inimigo para o jogador
        Vector3 directionToPlayer = player.GetComponent<Transform>().position - transform.position;

        // Verifica se o jogador está dentro do cone de visão do Spot Light
        float angleToPlayer = Vector3.Angle(transform.forward, directionToPlayer);

        if (angleToPlayer < enemySpotlight.spotAngle / 2 && directionToPlayer.magnitude <= detectionRange)
        {
            // Verifica se há algum objeto na linha de visão que está em uma layer que bloqueia a visão
            if (!Physics.Linecast(transform.position, player.GetComponent<Transform>().position, LayersBloqueadas))
            {
                return true; // Retorna verdadeiro se não houver bloqueio
            }
        }

        return false; // Retorna falso se o jogador estiver fora da visão ou bloqueado
    }

    IEnumerator Derrota(){
        pauseJogo.perdendo = true;
        alarmePolicia.SetActive(true);
        player.GetComponent<MovimentoPerso>().emAreaDeFala = true;

        yield return new WaitForSeconds(3f);

        Cursor.lockState = CursorLockMode.None;
        Cursor.visible = true;
        telaGameOver.SetActive(true);
        audios.SetActive(false);
    }

```

A área de visão se baseia em uma distância mínima do player para o policial, e do spotAngle atribuído no spotLight referente ao inimigo. Para impedir que ele veja o player atrás de objetos, utilizamos o linecast que liga uma linha entre o policial e o player com um parâmetro de layers bloqueadas, se ele tiver na área, mas está atrás de um objeto com essa layer, ele não é pego.

## Cenário
Está cena se passa dentro da rodoviária de Osasco, por conta da estação em si ser muito grande, resolvemos pegar algumas de suas características para implementá-las na cena, como seus pequenos comércios ao longo da estação, bilheteria, e outros, resolvemos criar uma estação mais compacta para a melhor experiência do jogador.

<img src="https://github.com/MariSantiago0/Projeto_470anos_SP/blob/main/img/fase2.png" alt="Fase2Modelagem1" width="600">

Quando iniciamos a fase, nos encontramos na parte de fora, onde fica o estacionamento e a rua, dando assim uma visão mais ampla do cenário.

<img src="https://github.com/MariSantiago0/Projeto_470anos_SP/blob/main/img/fase2.1.png" alt="Fase2Modelagem2" width="600">

Ao entrarmos, é possível ver uma bilheteria e uma pequena sala de espera ao canto, porém, na frente de nosso jogador, é nos apresentado as catracas que teremos que "burlar" para assim concluirmos nosso objetivo. As catracas possuem HingeJoint, que sofrem com uma força ao serem empurrados pelo player.

Quando pulamos, é possível ver que diversos polícias estão em nossa volta, e para que não sejamos vistos, devemos desviar ao máximo da luz verde que eles emitem, assim escapamos de sermos pegos.

Quando atravessamos a estação, nos deparamos com o trem em nossa frente, prestes a partir, onde devemos entrar para que a missão seja concluida.