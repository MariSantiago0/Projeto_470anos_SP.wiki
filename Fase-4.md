# Desenvolvimento Fase 4 no Unity
<p>Cena feita por Gustavo Henrique e Mariana Santiago 3°Jogos Digitais</p>

## Objetivo da cena
Investigar o Museu Ipiranga e descobrir quem está por trás do assassinato de Jorge.

## Mecânicas e objetos utilizados

### Mecânicas 
 - Código de colisões, para verificar se o jogador colidiu com algum objeto para acontecer um evento. 
```
public class ColisoesFase4 : MonoBehaviour
{
    public Transform porta;
    public AudioSource portaFechando;
    public AudioSource coletandoItem;
    public Transform portaCorredor;

    public int itemCount = 0;
    public int totalItems = 3;

    public GameObject espadaEstatua;
    public Inimigo inimigo;
    public GameObject canvaJokenpo;
    public GameObject txtTeclaE;
    public Text textoTela;
    public GameObject areaFalaComJade;
    public GameObject areaBrunaDesativar;
    public GameObject brunaConversaJade;
    public GameObject telaGameOver;
    public GameObject Audios;
    public GameObject elementosJokenpo;
    public Pausar pauseJogo;
    public JokenpoControle jokenpoScript;

    private bool naAreaJokenpo = false;

    void OnTriggerEnter(Collider other)
    {
        if (other.gameObject.CompareTag("caixa"))
        {
            Cursor.lockState = CursorLockMode.None;
            Cursor.visible = true;
            telaGameOver.SetActive(true);
            pauseJogo.perdendo = true;
            Audios.SetActive(false);
            GetComponent<MovimentoPerso>().emAreaDeFala = true;
        }

        if (other.gameObject.CompareTag("EnigmaMuseu"))
        {
            porta.eulerAngles = new Vector3(-90, 0, -90);
            portaFechando.Play();
            brunaConversaJade.SetActive(true);
            Destroy(other.gameObject);
            textoTela.enabled = true;
            textoTela.text = "Procure as 3 espadas perdidas da estátua";
        }
        if (other.gameObject.CompareTag("desativarObjeto"))
        {
            brunaConversaJade.SetActive(false);
            Destroy(other.gameObject);
        }

        if (other.gameObject.tag == "item")
        {
            coletandoItem.Play();
            Destroy(other.gameObject);
            itemCount++;

            if (itemCount >= totalItems)
            {
                AtivaEspada();
                textoTela.enabled = false;
                textoTela.text = "";
                areaFalaComJade.SetActive(true);
                areaBrunaDesativar.SetActive(true);
            }
        }
        if (other.gameObject.CompareTag("cmcMover"))
        {
            inimigo.podeMover = true;

        }
        if (other.gameObject.CompareTag("Jokenpo"))
        {
            if(!jokenpoScript.acabouJogo){
                txtTeclaE.SetActive(true);
                naAreaJokenpo = true;
            }
        }

    }
    
    void OnTriggerExit(Collider other)
    {
        if (other.gameObject.CompareTag("Jokenpo"))
        {
            txtTeclaE.SetActive(false);
            naAreaJokenpo = false;
        }
    }

    void Update()
    {
        if(!jokenpoScript.acabouJogo){
            if (naAreaJokenpo && Input.GetKeyDown(KeyCode.E))
            {
                gameObject.SetActive(false);
                elementosJokenpo.SetActive(true);
                canvaJokenpo.SetActive(true);
                Cursor.lockState = CursorLockMode.None;
            }

            if(canvaJokenpo.activeSelf == true){
                txtTeclaE.SetActive(false);
                naAreaJokenpo = false;
            }
        }
    }
    void Start()
    {
        if (espadaEstatua != null)
        {
            espadaEstatua.SetActive(false);
        }
    }

    void AtivaEspada()
    {
        if (espadaEstatua != null)
        {
            espadaEstatua.SetActive(true);
            porta.eulerAngles = new Vector3(-90, 0, 0);
            portaCorredor.eulerAngles = new Vector3(-90, 0, 0);

        }
    }
}
```

- Código para controlar as animações do Jokenpo.
```
public class ControleAnimacao : MonoBehaviour
{
    [SerializeField]
    private Animator PlayerChoiceHandlerAnimation, choiceAnimation;
    
    public void ResetAnimation()
    {
        PlayerChoiceHandlerAnimation.Play("showHandler");
        choiceAnimation.Play("removeChoices");
    }
    public void PlayerMadechoise()
    {
        PlayerChoiceHandlerAnimation.Play("removeHandler");
        choiceAnimation.Play("showChoices");
    }
} 
```
- Código que recebe ao jogador selecionar pedra, papel ou tesoura.
```
ublic class inputControle : MonoBehaviour
{
    private ControleAnimacao animacaoControle;
    private JokenpoControle controleJokenpo;

    private string playerChoice;

    void Awake() {
        animacaoControle = GetComponent<ControleAnimacao>();
        controleJokenpo = GetComponent<JokenpoControle>();
    }

    public void GetChoice(){
        string choiceName = UnityEngine.EventSystems.EventSystem.current.currentSelectedGameObject.name;

        GameChoices selectedChoice = GameChoices.NONE;

        switch(choiceName){
            case "Rock":
            selectedChoice = GameChoices.ROCK;
            break;

            case "Paper":
            selectedChoice = GameChoices.PAPER;
            break;

            case "Scissors":
            selectedChoice = GameChoices.SCISSORS;
            break;
        }
       controleJokenpo.SetChoices(selectedChoice);
       animacaoControle.PlayerMadechoise();
    }
}
```
- Código que aleatoriza a escolha do adversário e determina a condição de vitória ou derrota.

```
public enum GameChoices {
    NONE,
    ROCK,
    PAPER,
    SCISSORS
 }

public class JokenpoControle : MonoBehaviour
{
    public int pontosPlayer = 0;
    public int pontosBot = 0;
    public GameObject canva;
    public GameObject txtVitoria;
    public GameObject txtDerrota;
    public bool acabouJogo = false;
    public GameObject brunaAtivar;
    public GameObject barreiraInicio;
    public GameObject Player;
    public GameObject elementosJokenpo;
    public Animator animJade;
    public Animator animLari;

    [SerializeField]
    private Sprite rock_sprite, paper_sprite, scissors_sprite;

    [SerializeField]
    private Image playerChoice_Img, opChoice_img;

    [SerializeField]
    private Text infoText;

    private GameChoices player_Choice = GameChoices.NONE, op_Choice = GameChoices.NONE;
    private ControleAnimacao animacaoControle; 

    void Update(){
         if (pontosPlayer == 3 && !acabouJogo){
            StartCoroutine(Ganhou());
            animJade.SetBool("derrota", true);
            animJade.SetBool("jokenpo", false);
            pontosPlayer=0;
            pontosBot=0;
        }
        if (pontosBot == 3 && !acabouJogo){
            StartCoroutine(Perdeu());
            pontosPlayer=0;
            pontosBot=0;
        }
    }

    IEnumerator Perdeu(){

        yield return new WaitForSeconds(2f);

        animacaoControle.ResetAnimation();
        Cursor.lockState = CursorLockMode.Locked;

        yield return new WaitForSeconds(1f);

        txtDerrota.SetActive(true);
        canva.gameObject.SetActive(false);

        yield return new WaitForSeconds(2f);

        txtDerrota.SetActive(false);
        Player.SetActive(true);
        elementosJokenpo.SetActive(false);
    }

    IEnumerator Ganhou(){
        yield return new WaitForSeconds(2f);

        txtVitoria.SetActive(true);
        canva.gameObject.SetActive(false);   
        Cursor.lockState = CursorLockMode.Locked; 

        yield return new WaitForSeconds(2f);

        Player.SetActive(true);
        elementosJokenpo.SetActive(false);
        acabouJogo = true;
        txtVitoria.SetActive(false);
        brunaAtivar.SetActive(true);
        barreiraInicio.SetActive(false);

        yield return new WaitForSeconds(0.5f);

        Destroy(gameObject);
    }
    
    void Awake(){
        animacaoControle = GetComponent<ControleAnimacao>();
     }
     public void SetChoices(GameChoices gameChoices) {

        switch(gameChoices){
            case GameChoices.ROCK:
            player_Choice = GameChoices.ROCK;
            playerChoice_Img.sprite = rock_sprite;
            break;

            case GameChoices.PAPER:
            player_Choice = GameChoices.PAPER;
            playerChoice_Img.sprite = paper_sprite;
            break;

            case GameChoices.SCISSORS:
            player_Choice = GameChoices.SCISSORS;
            playerChoice_Img.sprite = scissors_sprite;
            break;
        }
        SetOpChoice();
        
        DetermineWinner();

    }

    void SetOpChoice(){
        int rnd = Random.Range(0, 3);

        switch(rnd){
            case 0:
            op_Choice = GameChoices.ROCK;
            opChoice_img.sprite = rock_sprite;
            break;

            case 1:
            op_Choice = GameChoices.PAPER;
            opChoice_img.sprite = paper_sprite;
            break;

            case 2:
            op_Choice = GameChoices.SCISSORS;
            opChoice_img.sprite = scissors_sprite;
            break;
        }
    }
    void DetermineWinner(){
        if(player_Choice == op_Choice){
            infoText.text = "Empate";
            StartCoroutine(DisplayWinnerAndRestart());
            return;
        }
        if(player_Choice == GameChoices.PAPER && op_Choice == GameChoices.ROCK){
            infoText.text = "Ganhou!";
            StartCoroutine(DisplayWinnerAndRestart());
            pontosPlayer ++;
            return;
        }
        if(op_Choice == GameChoices.PAPER && player_Choice == GameChoices.ROCK){
            infoText.text = "Perdeu!";
            StartCoroutine(DisplayWinnerAndRestart());
            pontosBot ++;
            return;
        }
        if(player_Choice == GameChoices.ROCK && op_Choice == GameChoices.SCISSORS){
            infoText.text = "Ganhou!";
            StartCoroutine(DisplayWinnerAndRestart());
            pontosPlayer ++;
            return;
        }
        if(op_Choice == GameChoices.ROCK && player_Choice == GameChoices.SCISSORS){
            infoText.text = "Perdeu!";
            StartCoroutine(DisplayWinnerAndRestart());
            pontosBot ++;
            return;
        }
        if(player_Choice == GameChoices.SCISSORS && op_Choice == GameChoices.PAPER){
            infoText.text = "Ganhou!";
            StartCoroutine(DisplayWinnerAndRestart());
            pontosPlayer ++;
            return;
        }
        if(op_Choice == GameChoices.SCISSORS && player_Choice == GameChoices.PAPER){
            infoText.text = "Perdeu!";
            StartCoroutine(DisplayWinnerAndRestart());
            pontosBot ++;
            return;
        }
       
    }

    IEnumerator DisplayWinnerAndRestart(){
        animJade.SetBool("jokenpo", true);
        animLari.SetBool("jokenpo", true);
        yield return new WaitForSeconds(1f);
        infoText.gameObject.SetActive(true);
    
        yield return new WaitForSeconds(2f);
        infoText.gameObject.SetActive(false);

        animacaoControle.ResetAnimation();
        animJade.SetBool("jokenpo", false);
        animLari.SetBool("jokenpo", false);
    }

}
```
- Código que faz o inimigo seguir um caminho predeterminado.
```
public class Inimigo : MonoBehaviour
{
    public Transform[] pontosCaminho;  
    public float speed = 3f;
    private int pontoAtual = 0;  
    private bool chegouNoUltimoPonto = false;
    public bool podeMover = false; 

    private Animator anim;

    void Start(){
        anim = GetComponent<Animator>();
    } 

    private void Update()
    {
        if (podeMover && pontoAtual < pontosCaminho.Length)
        {
            moveAtePonto(pontosCaminho[pontoAtual]);

            if (Vector3.Distance(transform.position, pontosCaminho[pontoAtual].position) < 0.1f)
            {
                pontoAtual++;
                if (pontoAtual == pontosCaminho.Length && !chegouNoUltimoPonto)
                {
                    transform.Rotate(0, 180, 0);
                    chegouNoUltimoPonto = true;
                    anim.SetBool("andando", false);
                }
            }
        }
    }

    private void moveAtePonto(Transform targetPoint)
    {
        Vector3 direction = (targetPoint.position - transform.position).normalized;
        transform.position += direction * speed * Time.deltaTime;
        transform.LookAt(targetPoint);
        anim.SetBool("andando", true);
    }

    private void OnTriggerEnter(Collider other)
    {
        if (other.gameObject.CompareTag("cmcMover"))
        {
            podeMover = true;
        }
    }
}
```

### Prints da cena
![Museu](https://github.com/MariSantiago0/Projeto_470anos_SP/blob/main/img/fase4.png)
![Sala Museu](https://github.com/MariSantiago0/Projeto_470anos_SP/blob/main/img/Museu-2.png)
![Sala Jade](https://github.com/MariSantiago0/Projeto_470anos_SP/blob/main/img/museu-3.png)
![Corredor Bruna](https://github.com/MariSantiago0/Projeto_470anos_SP/blob/main/img/museu-4.png)