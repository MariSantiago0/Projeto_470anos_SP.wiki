# Desenvolvimento Fase 5<p>
Feita por Nickolas Franco Garcia Lopes Avelino 3 jogos digitais.

## Video da execução da fase
https://youtu.be/cURh5AMD2hw

## Objetivo da cena
O objetivo da cena é fazer com que a larissa chegue consiga pegar o livro de seu falecido amigo na delegacia e assim acabar o jogo.

# Mecanicas e Objetos ultilizados
## Objetos (Asssets Unity)
Ultilizei diversos assets da asset stores, mas os principais foram esses três<p>

   - Para as ruas e cenarios do lado de fora
![ruas](https://github.com/MariSantiago0/Projeto_470anos_SP/assets/128262640/6742a2b8-9bbc-4972-80e2-edb848ccf675)
   - Os personagens animais
![bichos](https://github.com/MariSantiago0/Projeto_470anos_SP/assets/128262640/318024eb-b109-4cfb-9a2f-a1cac36aa81f)
   - Lado de dentro da delegacia
![office](https://github.com/MariSantiago0/Projeto_470anos_SP/assets/128262640/a7a71a87-5217-4b5c-a7c4-5672a5fe3f66)

## Mecanicas
  - Mudar entre os niveis da cena
```
public class Muda : MonoBehaviour
{

    public string ProximaFase;
    void OnTriggerEnter(Collider collider)
    {
        if(collider.gameObject.tag=="Player")
        {
            SceneManager.LoadScene(ProximaFase);
        }
    }

}
```
  - Voltar da tela final para o inicio
```
public class MenuPrincipal : MonoBehaviour
{

    [SerializeField] private string nomeDoLevelDeJogo;
    [SerializeField] private GameObject painelMenuInicial;
    public void Jogar ()
    {
        SceneManager.LoadScene(nomeDoLevelDeJogo);
    }



     public void SairJogo ()
    {
        Debug.Log("Sair do Jogo");
        Application.Quit();
    }
}
```
- Movimentação do personagem
```
public class Movimentação : MonoBehaviour
{
    private float velocidade = 5f;
    private Vector3 moveDirection = Vector3.zero;
    private CharacterController controller;

    private float rotationSpeed = 150f;
    private float gravidade = 9.8f;
    private float velocidadeVertical = 0f;

    // Start é chamado antes da atualização do primeiro frame
    void Start()
    {
        Cursor.lockState = CursorLockMode.Locked;
        controller = GetComponent<CharacterController>();
    }

    // Update é chamado uma vez por frame
    void Update()
    {
        // Movimentação
        moveDirection = new Vector3(Input.GetAxis("Horizontal"), 0, Input.GetAxis("Vertical")) * velocidade;
        moveDirection = transform.TransformDirection(moveDirection);

        // Gravidade
        if (controller.isGrounded)
        {
            velocidadeVertical = -gravidade * Time.deltaTime; // Aplica uma pequena gravidade para manter o personagem no chão
        }
        else
        {
            velocidadeVertical -= gravidade * Time.deltaTime; // Aplica a gravidade
        }

        moveDirection.y = velocidadeVertical;

        controller.Move(moveDirection * Time.deltaTime);

        // Rotação
        transform.Rotate(0, Input.GetAxis("Horizontal") * rotationSpeed * Time.deltaTime, 0);
    }
}
```

