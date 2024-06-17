# Desenvolvimento Fase 3 no Unity
<p>Cena feita por Gustavo Rocillo e Mariana Santiago 3°Jogos Digitais</p>

## Vídeo da execução do projeto
<a href="https://youtu.be/t6rnwkknWbk">Vídeo execução da cena</a>

## Objetivo da cena
O principal objetivo é introduzir a Larissa a investigar sobre a morte de seu melhor amigo.

## Mecânicas e objetos utilizados

### Mecânicas 
 - HUD de Menu para Começar o Jogo
 - HUD para Reiniciar o Jogo

Após o jogador perder, irá aparecer uma tela com o botão de reiniciar o jogo.
```
public void TrocarCenaReiniciar()
 {
     // muda a cena para a cena fase1
     SceneManager.LoadScene("parte1");
 } 
```

 - Colisores

Verifica se o jogador bateu em algum objeto.

```
public class Colisoes : MonoBehaviour

{
    public GameObject musica;
    public GameObject Bloqueio;
    public GameObject mensagem;
    public float contaMuco = 0;
    public TextMeshProUGUI  txtmucopego;
    public GameObject mucopego;

    void OnCollisionEnter(Collision collision)
    {
        if (collision.gameObject.tag == "Lari")
        {
            Destroy(collision.gameObject);
            contaMuco ++;
            txtmucopego.text="Muco pego: " + contaMuco;
        }
        if (collision.gameObject.tag == "Pessoa")
        {
            Cursor.lockState = CursorLockMode.None;
                        Cursor.visible = true;
            SceneManager.LoadScene("Perdeu");
        }
          if (collision.gameObject.tag == "Block")
        {
           mensagem.SetActive(true);
            Invoke("DestroyObject", 2f);
        }
        if (contaMuco == 10)
        {
            Destroy(Bloqueio);
            mucopego.SetActive(false);
        }
       if (collision.gameObject.tag == "Parte2")
        {
            SceneManager.LoadScene("escritorio");
        }
        
    }
    void DestroyObject()
    {
       mensagem.SetActive(false);
    }
    void OnTriggerStay(Collider batidao)    
{
        if (batidao.gameObject.tag == "som")
        {
            musica.SetActive(true);
        }
    }

  void OnTriggerExit(Collider batidao)    
  {
        musica.SetActive(false);
    }

    }
```

 - Falas

Falas individuais da protagonista.

```
public GameObject Sair;
    public GameObject Prox;
    public GameObject msgClick;
    public GameObject[] mensagem; 
    public int mensagemAtual = 0;
    public GameObject falas;
   
    public void NextMessage()
    {
        if (mensagemAtual < mensagem.Length - 1)
        {
            mensagem[mensagemAtual].SetActive(false);

            mensagemAtual++;

            mensagem[mensagemAtual].SetActive(true);
        }
    }
    public void Update()
    {
        Ray ray = Camera.main.ScreenPointToRay(Input.mousePosition);
        RaycastHit hit;

        if (Physics.Raycast(ray, out hit))
        {
            if (hit.collider.gameObject.tag == "crime")
            {
                msgClick.SetActive(true);
            }
             else
            {
                msgClick.SetActive(false);
            }

            if (Input.GetMouseButtonDown(0) && hit.collider.gameObject.tag == "crime" )
        {
            falas.SetActive(true);
            Cursor.lockState = CursorLockMode.None;
                        Cursor.visible = true; 
        }
        }
        if (mensagemAtual == 2);
        {
        Sair.SetActive(true);
        }   
    }
   
    public void FecharFala()
    {
        falas.SetActive(false);
        Cursor.lockState = CursorLockMode.Locked;
    }

}
```

 - Rotação do Mouse

Rotaciona a visão de acordo com o mouse.

```
public class MouseRotacao : MonoBehaviour
{
    public enum RotationAxes
    {
        MouseXAndY = 0,
        MouseX = 1
    }
    //instancia o enum
    public RotationAxes axes = RotationAxes.MouseXAndY;
    //instancia os valores de rotação
    public float sensitivityHor = 5.0f;
    //minimo e máximos
    public float minimumVert = -45.0f;
    public float maximumVert = 45.0f;
    //valor inicial
    private float _rotationX = 0;
    void Start()
    {
        //verifica se o componente existe
        Rigidbody body = GetComponent<Rigidbody>();
        if (body != null)
            body.freezeRotation = true;
    }
    void Update()
    {
        if (axes == RotationAxes.MouseX)
        {
            transform.Rotate(0, Input.GetAxis("Mouse X") * sensitivityHor, 0);
        }
        {
            float delta = Input.GetAxis("Mouse X") * sensitivityHor;
            float rotationY = transform.localEulerAngles.y + delta;
            transform.localEulerAngles = new Vector3(_rotationX, rotationY, 0);
        }
    }
}
```
 - Movimentação

Código que move o personagem do jogador.

```
public class Movimento : MonoBehaviour
{
    Vector3 m;
    // Start is called before the first frame update
    void Start()
    {
        m.x = 0.0f;
        m.y = 0.0f;
        m.z = 0.0f;
    }

    // Update is called once per frame
    void Update()
    {
        if (Input.GetKey(KeyCode.S))
        {
            m.x = 0.01f;
            Movimento(m);
            m.x = 0.0f;
        }
        if (Input.GetKey(KeyCode.W))
        {
            m.x = -0.01f;
            Movimento(m);
            m.x = 0.0f;

        }
        if (Input.GetKey(KeyCode.A))
        {
            m.z = -0.01f;
            Movimento(m);
            m.z = 0.0f;
        }
        if (Input.GetKey(KeyCode.D))
        {
            m.z = 0.01f;
            Movimento(m);
        }
        if (Input.GetKey(KeyCode.Space))
        {
            m.y = 0.025f;
            Movimento(m);
            m.y = 0.0f;
        }
        void Movimento(Vector3 m)
        {
            transform.Translate(m);
        }
    }
}
```
 - Raycast para Senha

Verifica se o jogador chegou perto do aparelho de senha e do livro.
``` 
public class Raycast : MonoBehaviour
{
    public GameObject msgClick;
    public GameObject msgLivro;
    public GameObject painelSenha;
    public GameObject camera1;
    public GameObject camera2; 
    public GameObject anotacao;
    
    
    void Update()
    {
        Ray ray = Camera.main.ScreenPointToRay(Input.mousePosition);
        RaycastHit hit;

        if (Physics.Raycast(ray, out hit))
        {
            if (hit.collider.gameObject.tag == "senha")
            {
                msgClick.SetActive(true);
            }
            else
            {
                msgClick.SetActive(false);
            }
            if (hit.collider.gameObject.tag == "livro")
            {
                msgLivro.SetActive(true);
            }
            else
            {
                msgLivro.SetActive(false);
            }
            if (Input.GetMouseButtonDown(0) && hit.collider.gameObject.tag == "livro")
            {
                
                anotacao.SetActive(true);
                camera1.SetActive(false);
                camera2.SetActive(true);
                msgLivro.SetActive(false);
            }
            else {
                anotacao.SetActive(false);
                camera1.SetActive(true);
                camera2.SetActive(false);
            }
        }
        else
        {
            msgClick.SetActive(false);
        }

        if (Input.GetMouseButtonDown(0) && hit.collider.gameObject.tag == "senha" )
        {
            painelSenha.SetActive(true);
            Cursor.lockState = CursorLockMode.None;
                        Cursor.visible = true;        
        }
        
    }
}
```

 - Inserir a Senha

Verifica se a senha inserida foi a determinada, com as opções de sair, escrever e verificar.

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

    void Sair()
    {
        painelSenha.SetActive(false);
        Cursor.lockState = CursorLockMode.Locked;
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
            input = "";
        }
    }
}
```


### Objetos 
 - Modelados pelo Gustavo Rocillo

#### Screenshots
![caminho](https://github.com/MariSantiago0/Projeto_470anos_SP/blob/main/img/caminho.jpg)
![beco](https://github.com/MariSantiago0/Projeto_470anos_SP/blob/main/img/beco.jpg)
![escritorio](https://github.com/MariSantiago0/Projeto_470anos_SP/blob/main/img/escritorio.jpg)


