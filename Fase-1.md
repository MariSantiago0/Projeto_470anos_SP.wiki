# Desenvolvimento Fase 1 no Unity
<p>Cena feita por Gustavo Henrique e Mariana Santiago 3°Jogos Digitais</p>

## Objetivo da cena
O principal objetivo é introduzir a Larissa a investigar sobre a morte de seu melhor amigo.

## Mecânicas e objetos utilizados

### Mecânicas 

 - História Inicial

Código para a cutscene do inicio do jogo.
 
```

public class HistoriaInicial : MonoBehaviour
{
    public GameObject telaTransicao;
    // Start is called before the first frame update
    void Start()
    {
        StartCoroutine(mudarCena());
        Cursor.lockState = CursorLockMode.Locked;
    }

    // Update is called once per frame
    void Update()
    {
        
    }

    IEnumerator mudarCena(){
        yield return new WaitForSeconds(10f);

        telaTransicao.SetActive(true);
        telaTransicao.GetComponent<Animator>().SetInteger("transition", 2);

        yield return new WaitForSeconds(4f);

        SceneManager.LoadScene("Fase1");
    }
}

```
 - Colisões

Verifica se o jogador colidiu em algum objeto, para assim gerar um evento.

```
public class Colisoes : MonoBehaviour

{
    public GameObject musica;
    public GameObject Bloqueio;
    public float contaMuco = 0;
    public Text txtmucopego;
    public GameObject mucopego;

    public GameObject telaGameOver;
    public GameObject Audios;

    public GameObject AudioPessoas;

    public GameObject telaTransicaoTeleporte;

    public Transform entradaEscritorio;

    public Pausar pauseJogo;

    public string textoBlock;

    void OnCollisionEnter(Collision collision)
    {
        if(collision.gameObject.tag == "Block"){
            if (contaMuco < 10)
            {
                GetComponent<MovimentoPerso>().frasesTela.enabled = true;
                GetComponent<MovimentoPerso>().frasesTela.text = textoBlock;
            }
        }

        if (collision.gameObject.tag == "Pessoa")
        {
            Derrota();
        }

        if (contaMuco >= 10)
        {
            Destroy(Bloqueio);
            mucopego.SetActive(false);
        }
    }

    void OnCollisionExit(Collision collision)
    {
        if(collision.gameObject.tag == "Block"){
            GetComponent<MovimentoPerso>().frasesTela.enabled = false;
            GetComponent<MovimentoPerso>().frasesTela.text = ""; 
        }
    }

    void OnTriggerEnter(Collider other)
    {
        if (other.gameObject.tag == "Lari")
        {
            Destroy(other.gameObject);
            contaMuco++;
            txtmucopego.text = "Mucos pegos: " + contaMuco + "/10";
        }

        if (other.gameObject.tag == "musicas")
        {
            musica.SetActive(true);
        }

        if (other.gameObject.tag == "Parte2")
        {
            StartCoroutine(teleportarEscritorio());
        }
    }

    void OnTriggerExit(Collider other)    
    {
        if (other.gameObject.tag == "musicas")
        {
            musica.SetActive(false);
        }
    }

    private void Derrota(){
        pauseJogo.perdendo = true;
        Cursor.lockState = CursorLockMode.None;
        Cursor.visible = true;
        telaGameOver.SetActive(true);
        Audios.SetActive(false);
        GetComponent<MovimentoPerso>().emAreaDeFala = true;
    }

    IEnumerator teleportarEscritorio()
    {
        telaTransicaoTeleporte.SetActive(true);
        telaTransicaoTeleporte.GetComponent<Animator>().SetInteger("transition", 1);

        yield return new WaitForSeconds(1f);

        Vector3 posicaoPlayerEscritorio = entradaEscritorio.position;
        transform.position = posicaoPlayerEscritorio;
        GetComponent<MovimentoPerso>().enabled = false;
        AudioPessoas.SetActive(false);

        yield return new WaitForSeconds(1f);

        telaTransicaoTeleporte.GetComponent<Animator>().SetInteger("transition", 2);

        yield return new WaitForSeconds(0.5f);

        GetComponent<MovimentoPerso>().enabled = true;

        yield return new WaitForSeconds(0.5f);

        telaTransicaoTeleporte.GetComponent<Animator>().SetInteger("transition", 0);
        telaTransicaoTeleporte.SetActive(false);
    }

}
```

 - Ler Livro

Fala no final da frase que leva o jogador a segunda fase.

```
public class LerLivro : MonoBehaviour
{
    public GameObject cameraEscritorio;
    public GameObject Player;
    public GameObject PlayerEscritorio;

    public Text frasesTeclas;

    public GameObject telaLivro;

    public Transform posicaoLendo;

    public GameObject ElementosFalas;
    public Text falas;

    public Animator transicaoFalas;
    public Animator transicaoLari;

    public GameObject telaTransicao;

    public Pausar pauseJogo;

    private bool lerLivro = false;
    private bool livroAberto = false;
    private bool impedirVariasFalas = false;
    // Start is called before the first frame update
    void Start()
    {
        
    }

    // Update is called once per frame
    void Update()
    {
        if (lerLivro && Input.GetKeyDown(KeyCode.F))
        {
            StartCoroutine(telaIngresso());
            lerLivro = false;
        }

        if (livroAberto && !impedirVariasFalas && Input.GetKeyDown(KeyCode.F))
        {
            StartCoroutine(fimDaFase());
            impedirVariasFalas = true;
        }
    }
    
    IEnumerator fimDaFase(){
        ElementosFalas.SetActive(true);
        telaLivro.SetActive(false);
        pauseJogo.perdendo = true;

        yield return new WaitForSeconds(1f);

        falas.enabled = true;
        falas.text = "Seja lá quem estiver espalhando esses mucos, foi para o teatro municipal.";
        transicaoFalas.SetInteger("transition", 1);
        transicaoLari.SetInteger("transition", 1);

        yield return new WaitForSeconds(2f); // Tempo para exibir a fala

        yield return new WaitUntil(() => Input.GetKeyDown(KeyCode.Space)); // Espera até que o jogador pressione a tecla Espaço

        transicaoFalas.SetInteger("transition", 2);
        transicaoLari.SetInteger("transition", 2);

        yield return new WaitForSeconds(1f); // Tempo para transição entre as falas

        ElementosFalas.SetActive(false);

        yield return new WaitForSeconds(1f);

        telaTransicao.SetActive(true);
        telaTransicao.GetComponent<Animator>().SetInteger("transition", 2);

        yield return new WaitForSeconds(2f);

        AudioListener.volume = 0;

        yield return new WaitForSeconds(5f);

        SceneManager.LoadScene("Fase2");
    }

    IEnumerator telaIngresso(){
        Player.SetActive(false);
        PlayerEscritorio.SetActive(true);
        cameraEscritorio.SetActive(true);
        telaLivro.SetActive(true);
        frasesTeclas.enabled = false;
        frasesTeclas.text = "";

        yield return new WaitForSeconds(1f);

        livroAberto = true;
    }

    void OnTriggerEnter(Collider other)
    {
        if (other.gameObject.CompareTag("Player"))
        {
            frasesTeclas.enabled = true;
            frasesTeclas.text = "Aperte \"F\" para ler";
            lerLivro = true;
        }    
    }

    void OnTriggerExit(Collider other)
    {
        if (other.gameObject.CompareTag("Player"))
        {
            frasesTeclas.enabled = false;
            frasesTeclas.text = "";
            lerLivro = false;
        }
    }
}
```

 - Senha

Para fazer um painel de senha funcional.

```
public class Senha : MonoBehaviour
{
    public Button[] buttons; 
    public GameObject painelSenha;
    private string password = "231"; 
    private string input = ""; 
    public GameObject win;
    public GameObject lose;
    public GameObject porta;

    public Text frasesTeclas;

    private bool abrirTelaSenha;
    private bool telaAberta;

    public void Sair()
    {
        input = "";
        painelSenha.SetActive(false);
        telaAberta = false;
        Cursor.lockState = CursorLockMode.Locked;
        win.SetActive(false);
        lose.SetActive(false);
    }
    public void Reiniciar()
    {
        input = "";
        win.SetActive(false);
        lose.SetActive(false);
    }

    void Start()
    {
        for (int i = 0; i < buttons.Length; i++)
        {
            int buttonNumber = i + 1;
            buttons[i].onClick.AddListener(() => OnButtonClicked(buttonNumber));
        }
    }

    void Update()
    {
        if(telaAberta){
            Cursor.lockState = CursorLockMode.None;
        }

        if (abrirTelaSenha)
        {
            if (Input.GetKeyDown(KeyCode.F))
            {
                painelSenha.SetActive(true);
                telaAberta = true;
            }
        }
    }

    void OnButtonClicked(int buttonNumber)
    {
        input += buttonNumber.ToString();

        if (input.Length == 3)
        {
            if (input == password)
            {
                win.SetActive(true);
                porta.transform.eulerAngles = new Vector3(-90, 0, 90);
            }
            else
            {
                lose.SetActive(true);
            }
        }
    }

    void OnTriggerEnter(Collider other)
    {
        if (other.gameObject.tag == "Player")
        {
            frasesTeclas.enabled = true;
            frasesTeclas.text = "Aperte \"F\" para digitar a senha";
            abrirTelaSenha = true;
        }
    }

    void OnTriggerExit(Collider other)
    {
        if (other.gameObject.tag == "Player")
        {
            frasesTeclas.enabled = false;
            frasesTeclas.text = "";
            abrirTelaSenha = false;
        }
    }
}
```

#### Screenshots
![cena crime](https://github.com/MariSantiago0/Projeto_470anos_SP/blob/main/img/fase1-1.png)
![caminho](https://github.com/MariSantiago0/Projeto_470anos_SP/blob/main/img/fase1-2.png)
![beco](https://github.com/MariSantiago0/Projeto_470anos_SP/blob/main/img/fase1-3.png)
![escritorio](https://github.com/MariSantiago0/Projeto_470anos_SP/blob/main/img/fase1-4.png)

