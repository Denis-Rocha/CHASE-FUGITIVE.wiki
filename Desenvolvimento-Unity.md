# FASE 1 
1. menuPrincipalManager <br>
Gerencia o menu principal do jogo, permitindo navegar entre as opções, iniciar o jogo ou sair.<br>

Funções:<br>
Jogar: Carrega uma nova cena especificada.<br>
AbrirOpcoes / FecharOpcoes: Alternam entre o painel do menu inicial e o painel de opções.<br>
SairJogo: Encerra o aplicativo.<br>
Propriedades:<br>
Nome da cena do jogo e referências aos painéis do menu inicial e de opções.<br>



```C# 
using System.Collections;
using System.Collections.Generic;
using UnityEngine;
using UnityEngine.SceneManagement;

public class menuPrincipalManager : MonoBehaviour
{
    [SerializeField] private string nomeDoLevelDeJogo;
    [SerializeField] private GameObject painelMenuInicial;
    [SerializeField] private GameObject painelOpcoes;
    public void Jogar()
    {
        SceneManager.LoadScene(nomeDoLevelDeJogo);

    }

    public void AbrirOpcoes()
    {
        painelMenuInicial.SetActive(false);
        painelOpcoes.SetActive(true);

    }

    public void FecharOpcoes()

    {
        painelOpcoes.SetActive(false);
        painelMenuInicial.SetActive(true);

    }

    public void SairJogo()
    {
        Application.Quit();

    }
}
```
<br>

2. PlayerController<br>
Controla os movimentos do jogador, a interação com a câmera e ações como ataque e animações.<br>

Funções Principais:<br>
Movimentação: Controla o deslocamento usando CharacterController, com suavização de movimentos e física de queda.<br>
Câmera: Gerencia a rotação, colisões e a posição baseada na visão do jogador.<br>
Passos: Ativa/desativa sons ao andar.<br>
Combate: Dispara animações de ataque ao clicar no botão esquerdo do mouse.<br>
Detalhes:<br>
Configurações ajustáveis como sensibilidade do mouse, força do pulo, e camadas de colisão.<br>

```C#
using UnityEngine;

public class PlayerController : MonoBehaviour
{
    [Header("Movimentação")]
    public float moveSpeed = 5f;
    public float jumpForce = 5f;
    private CharacterController controller;
    private Animator anim;

    private Vector3 moveDirection;
    private Vector3 smoothMoveVelocity;
    private float fallSpeed;

    [Header("Câmera")]
    public Transform cameraPivot; // Ponto de rotação da câmera
    public Transform playerCamera; // A câmera principal

    public float mouseSensitivity = 2f;
    public float cameraDistance = 3f; // Distância máxima da câmera
    public float minDistance = 1f; // Distância mínima da câmera
    public float cameraCollisionRadius = 0.2f; // Raio da esfera para colisão
    public LayerMask collisionMask; // Máscara de colisão para objetos

    public GameObject SomPassos;

    private float xRotation = 0f;
    private RaycastHit hit;

    void Start()
    {
        controller = GetComponent<CharacterController>();
        anim = GetComponent<Animator>();
        Cursor.lockState = CursorLockMode.Locked;
    }

    void Update()
    {
        HandleMovement();
        HandleCameraRotation();
        HandleCombat();
        Passos();
    }

    void LateUpdate()
    {
        HandleCameraCollision();
    }

    private void HandleMovement()
    {
        float horizontal = Input.GetAxisRaw("Horizontal");
        float vertical = Input.GetAxisRaw("Vertical");

        Vector3 forward = cameraPivot.forward;
        Vector3 right = cameraPivot.right;

        forward.y = 0;
        right.y = 0;
        forward.Normalize();
        right.Normalize();

        Vector3 targetDirection = (forward * vertical + right * horizontal).normalized * moveSpeed;
        moveDirection = Vector3.SmoothDamp(moveDirection, targetDirection, ref smoothMoveVelocity, 0.1f);

        if (controller.isGrounded)
        {
            fallSpeed = 0f;
            if (Input.GetKey(KeyCode.Space))
            {
                fallSpeed = jumpForce;
            }
        }
        else
        {
            fallSpeed -= 15f * Time.deltaTime;
        }

        moveDirection.y = fallSpeed;
        controller.Move(moveDirection * Time.deltaTime);

       

        anim.SetBool("correndo", horizontal != 0 || vertical != 0);
    }

    private void HandleCameraRotation()
    {
        float mouseX = Input.GetAxis("Mouse X") * mouseSensitivity;
        float mouseY = Input.GetAxis("Mouse Y") * mouseSensitivity;

        xRotation -= mouseY;
        xRotation = Mathf.Clamp(xRotation, -90f, 90f);

        cameraPivot.localRotation = Quaternion.Euler(xRotation, 0f, 0f);
        transform.Rotate(Vector3.up * mouseX);
    }

    private void HandleCameraCollision()
    {
        Vector3 desiredPosition = cameraPivot.position - cameraPivot.forward * cameraDistance;

        if (Physics.SphereCast(cameraPivot.position, cameraCollisionRadius, -cameraPivot.forward, out hit, cameraDistance, collisionMask))
        {
            float adjustedDistance = Mathf.Clamp(hit.distance, minDistance, cameraDistance);
            desiredPosition = cameraPivot.position - cameraPivot.forward * adjustedDistance;
        }

        playerCamera.position = desiredPosition;
        playerCamera.LookAt(cameraPivot);
    }

    private void Passos()
    {
        if (Input.GetKey(KeyCode.W) || Input.GetKey(KeyCode.S) || Input.GetKey(KeyCode.A) || Input.GetKey(KeyCode.D))
        {
            SomPassos.SetActive(true);
        }
        else { SomPassos.SetActive(false); }

    }

    private void HandleCombat()
    {
        if (Input.GetMouseButtonDown(0)) // Botão esquerdo do mouse pressionado
        {
       
           anim.SetTrigger("ataque");
        }

    }
}
```
<br>


3. Inimigo<br>
Script básico que controla a vida do inimigo e seu comportamento ao morrer.<br>

Funções:<br>
Monitora a vida do inimigo.<br>
Ao atingir zero vida, desativa componentes como animação, movimento e colisores.<br>

```C#
using System.Collections;
using System.Collections.Generic;
using UnityEngine;

public class Inimigo : MonoBehaviour

{
    public int VidaInimigo;
    // Start is called before the first frame update
    void Start()
    {

    }

    // Update is called once per frame
    void Update()
    {
        if (VidaInimigo <= 0)
        {
            GetComponent<Animator>().SetBool("morrendo", true);
            Destroy(GetComponent<EnemyCombat>());
            GetComponent<Collider>().enabled = false;
            GetComponent<Rigidbody>().isKinematic = true;
            Destroy(GetComponent<InimigoMovimentoECombate>());

        }
    }
}
```
<br>
4. PauseMenu<br>
Gerencia a funcionalidade de pausa do jogo.<br>

Funções:<br>
Alterna entre o estado de pausa e jogo ativo.<br>
Controla a visibilidade de menus e configurações.<br>
Reinicia o nível ou retorna ao menu principal.<br>


```c#
 using UnityEngine;
using UnityEngine.SceneManagement;

public class PauseMenu : MonoBehaviour
{
    public GameObject pauseMenuUI; // Referência ao Canvas do Menu de Pausa
    public GameObject settingsCanvas; // Referência ao Canvas das Configurações
    private bool isPaused = false;

    void Update()
    {
        // Verifica se o jogador pressionou ESC
        if (Input.GetKeyDown(KeyCode.Escape))
        {
            if (isPaused)
                ResumeGame();
            else
                PauseGame();
        }
    }

    public void PauseGame()
    {
        pauseMenuUI.SetActive(true);
        settingsCanvas.SetActive(false); // Garante que as configurações estão ocultas
        Time.timeScale = 0f; // Congela o tempo do jogo
        isPaused = true;

        // Libera o cursor
        Cursor.lockState = CursorLockMode.None; // Desbloqueia o cursor
        Cursor.visible = true; // Torna o cursor visível
    }

    public void ResumeGame()
    {
        pauseMenuUI.SetActive(false);
        settingsCanvas.SetActive(false); // Garante que as configurações estão ocultas
        Time.timeScale = 1f; // Retoma o tempo do jogo
        isPaused = false;

        // Trava o cursor novamente
        Cursor.lockState = CursorLockMode.Locked; // Trava o cursor no centro
        Cursor.visible = false; // Esconde o cursor
    }

    public void OpenSettings()
    {
        settingsCanvas.SetActive(true); // Mostra o canvas das configurações
        pauseMenuUI.SetActive(false); // Oculta o menu de pausa
    }

    public void CloseSettings()
    {
        settingsCanvas.SetActive(false); // Oculta o canvas das configurações
        pauseMenuUI.SetActive(true); // Retorna ao menu de pausa
    }

    public void RestartLevel()
    {
        Time.timeScale = 1f; // Garante que o tempo volte ao normal
        SceneManager.LoadScene(SceneManager.GetActiveScene().buildIndex);
    }

    public void LoadMainMenu()
    {
        Time.timeScale = 1f;
        SceneManager.LoadScene("MainMenu"); // Certifique-se de que o nome da cena está correto
    }
}
```
<br>
5. PlayerCombat<br>
Gerencia o combate do jogador, verificando colisões com inimigos e causando dano.<br>

Funções:<br>
Detecta a presença de inimigos no alcance de ataque.<br>
Aplica dano ao inimigo atual.<br>
Detalhes:<br>
Usa colisões para determinar a interação com inimigos.<br>


```C#
using System.Collections;
using System.Collections.Generic;
using Unity.VisualScripting;
using UnityEngine;

public class PlayerCombat : MonoBehaviour
{
    [Header("Configurações de Combate")]
    public int damage; // Dano causado pelo ataque
    private bool enemyInRange = false; // Verifica se o inimigo está na área
    private GameObject currentEnemy; // Referência ao inimigo na área



    public void Atacar(){
        if (enemyInRange) {
            currentEnemy.GetComponent<Inimigo>().VidaInimigo-=damage;
            
        }
    
    } 


    void OnCollisionStay(Collision collision)
    {
        // Verifica se o objeto que entrou na área tem a tag "Inimigo"
        if (collision.gameObject.CompareTag("inimigo"))
        {
            enemyInRange = true;
            currentEnemy = collision.gameObject; // Armazena o inimigo atual
            Debug.Log("Inimigo detectado no alcance.");
        }
    }

     void OnCollisionExit(Collision collision)
    {
        // Verifica se o objeto que saiu da área tem a tag "Inimigo"
        if (collision.gameObject.CompareTag("inimigo"))
        {
            enemyInRange = false;
            currentEnemy = null; // Remove o inimigo atual
            Debug.Log("Inimigo saiu do alcance.");
        }
    }
}

```
<br>
6. EnemyCombat<br>
Gerencia o ataque do inimigo ao jogador.<br>

Funções:<br>
Detecta a proximidade do jogador para ativar ataques.<br>
Aplica dano periodicamente ao jogador enquanto ele estiver no alcance.<br>
Detalhes:<br>
Inclui lógica de animação para estados de ataque.<br>

```C#
using UnityEngine;

public class EnemyCombat : MonoBehaviour
{
    [Header("Configurações de Combate")]
    public int damage = 10; // Dano causado pelo inimigo
    public float attackInterval = 2f; // Intervalo entre ataques
    private bool playerInRange = false; // Verifica se o jogador está na área
    public GameObject player; // Referência ao jogador
    private Animator animator;


    private void Start()
    {
        animator = GetComponent<Animator>();
    }
    void Update()
    {
        if (playerInRange)
        {
            animator.SetBool("ataque", true);
        }
        else
        {
            animator.SetBool("ataque", false);
        }
        }

    public void AtacarJogador()
    {
        if (playerInRange)
        {
            player.GetComponent<PlayerHealth>().TomarDano(damage);
            Debug.Log("O inimigo causou " + damage + " de dano ao jogador!");
      
        }
    }

    private void OnCollisionStay(Collision collision)
    {
        // Verifica se o objeto na área de colisão tem a tag "Player"
        if (collision.gameObject.CompareTag("Player"))
        {
            playerInRange = true;
    
            Debug.Log("Jogador está no alcance do inimigo.");
        }
    }

    private void OnCollisionExit(Collision collision)
    {
        // Verifica se o jogador saiu da área de colisão
        if (collision.gameObject.CompareTag("Player"))
        {
            playerInRange = false;
            Debug.Log("Jogador saiu do alcance do inimigo.");
        }
    }
}

```
<br>
7. DistanciaChave<br>
Exibe a distância entre o jogador e as chaves ou o fim do labirinto.<br>

Funções:<br>
Calcula a distância até o objeto relevante.<br>
Atualiza o contador de chaves coletadas.<br>
Remove chaves do cenário ao coletá-las.<br>

```C#
using UnityEngine;
using TMPro;

public class DistanciaChave : MonoBehaviour
{
    public TextMeshProUGUI distanceText; // Referência ao componente TextMeshPro para mostrar a distância
    private Transform player; // Referência ao jogador
    public Transform fimlabirinto;
    private int keysCollected = 0; // Contador de chaves coletadas
    private int totalKeys = 3; // Total de chaves necessárias

    void Start()
    {
        player = GetComponent<Transform>();
    }

    void Update()
    {
        if (keysCollected < totalKeys)
        {
            // Encontra a chave mais próxima
            GameObject closestKey = FindClosestKey();

            if (closestKey != null)
            {
                // Calcula a distância entre o jogador e a chave mais próxima
                float distance = Vector3.Distance(player.position, closestKey.transform.position);

                // Exibe a distância no TextMeshPro
                distanceText.text = Mathf.Round(distance) + " Metros";
            }
        }
        else if (fimlabirinto != null)
        {
            // Quando todas as chaves são coletadas, exibe a distância até o fim do labirinto
            float distanceToReferencia = Vector3.Distance(player.position, fimlabirinto.position);
            distanceText.text =Mathf.Round(distanceToReferencia) + " Metros";
        }
    }

    void OnTriggerEnter(Collider other)
    {
        // Verifica se o jogador colidiu com uma chave
        if (other.CompareTag("chave"))
        {
            // Incrementa o contador de chaves coletadas
            keysCollected++;

            // Remove a chave do cenário
            Destroy(other.gameObject);

            // Atualiza o texto para indicar quantas chaves faltam
            if (keysCollected < totalKeys)
            {
                distanceText.text = "Chaves coletadas: " + keysCollected + "/" + totalKeys;
            }
        }
    }

    // Função para encontrar o objeto com a tag "chave" mais próximo do jogador
    GameObject FindClosestKey()
    {
        GameObject[] keys = GameObject.FindGameObjectsWithTag("chave"); // Acha todos os objetos com a tag "chave"
        GameObject closest = null;
        float minDistance = Mathf.Infinity;

        foreach (GameObject key in keys)
        {
            float distance = Vector3.Distance(player.position, key.transform.position);

            if (distance < minDistance)
            {
                closest = key;
                minDistance = distance;
            }
        }

        return closest;
    }
}

```
<br>
8. PlayerHealth<br>
Gerencia a saúde do jogador, incluindo dano e lógica de morte.<br>

Funções:<br>
Aplica dano ao jogador e verifica se a saúde chega a zero.<br>
Reinicia a cena após uma animação de morte.<br>

```C#
using System.Collections;
using UnityEngine;
using UnityEngine.SceneManagement; // Importar para reiniciar a cena

public class PlayerHealth : MonoBehaviour
{
    public int maxHealth = 100; // Vida máxima do jogador

    public void TomarDano(int dano)
    {
        maxHealth -= dano;
        Debug.Log("Jogador tomou " + dano + " de dano! Vida restante: " + maxHealth);

        if (maxHealth <= 0)
        {
            Morrer();
        }
    }

    private void Morrer()
    {
        Debug.Log("Jogador morreu!");
        StartCoroutine(Morrendo());
    }


    IEnumerator Morrendo()
    {
        GetComponent<PlayerController>().enabled = false;
        GetComponent<Animator>().SetBool("morrendo", true);
        GetComponent<Animator>().SetBool("correndo", false);

        yield return new WaitForSeconds(5f);
        SceneManager.LoadScene(SceneManager.GetActiveScene().name);
    }
}
```

<br>

# FASE 2
<br>
9. MoveToTarget<br>
Controla um objeto que se move em direção a um destino.<br>

Funções:<br>
Move o objeto até o alvo especificado.<br>
Desativa o objeto e ativa o movimento de outras estátuas ao chegar.<br>
Integra animações durante o movimento.<br>

```C#
using UnityEngine;

public class MoveToTarget : MonoBehaviour
{
    public Transform target;
    public float speed = 5f;
    public StatueMovement[] statues;
    public Animator animator;
    private bool hasReachedDestination = false;

    private void Start()
    {

        if (animator != null)
        {
            animator.SetBool("correndo", true);
        }
    }

    private void Update()
    {

        if (!hasReachedDestination && target != null)
        {
            Vector3 direction = (target.position - transform.position).normalized;
            transform.position = Vector3.MoveTowards(transform.position, target.position, speed * Time.deltaTime);


            if (Vector3.Distance(transform.position, target.position) < 0.1f)
            {
                hasReachedDestination = true;


                if (animator != null)
                {
                    animator.SetBool("correndo", false);
                }


                foreach (var statue in statues)
                {
                    statue.StartMovement();
                }


                gameObject.SetActive(false);
            }
        }
    }
}
```
<br>
10. StatueMovement<br>
Define um movimento de "ziguezague" para estátuas ativadas.<br>

Funções:<br>
Movimenta a estátua com um padrão de deslocamento definido.<br>
Reinicia a cena se o jogador colidir com a estátua.<br>

```C#
using UnityEngine;
using UnityEngine.SceneManagement; 

public class StatueMovement : MonoBehaviour
{
    public float speed = 2f; 
    public float distance = 3f; 
    public float zigzagWidth = 1f; 
    private bool isMoving = false; 

    private Vector3 startPos;

    private void Start()
    {
        startPos = transform.position; 
    }

    private void Update()
    {
        if (isMoving)
        {
          
            float zMovement = Mathf.PingPong(Time.time * speed, distance); 
            float xMovement = Mathf.Sin(Time.time * speed) * zigzagWidth; 

            transform.position = new Vector3(startPos.x + xMovement, startPos.y, startPos.z + zMovement);
        }
    }

   
    public void StartMovement()
    {
        isMoving = true;
    }

  
    private void OnTriggerEnter(Collider other)
    {
        if (other.CompareTag("Player"))
        {
            SceneManager.LoadScene(SceneManager.GetActiveScene().buildIndex);
        }
    }
}
```
<br>
11. HealthBarUI<br>
Sincroniza a barra de vida do jogador com seu estado atual de saúde.<br>

Funções:<br>
Inicializa o valor máximo da barra.<br>
Atualiza a barra de vida conforme o jogador sofre dano.<br>

```C#
using UnityEngine;
using UnityEngine.UI; // Necessário para usar elementos de UI

public class HealthBarUI : MonoBehaviour
{
    public Slider healthSlider; // Referência ao Slider da barra de vida
    public PlayerHealth playerHealth; // Referência ao script de vida do jogador

    void Start()
    {
        // Configura o valor inicial da barra de vida
        healthSlider.maxValue = playerHealth.maxHealth;
        healthSlider.value = playerHealth.maxHealth;
    }

    void Update()
    {
        // Atualiza a barra de vida com o valor atual da vida do jogador
        healthSlider.value = playerHealth.maxHealth;
    }
}

```
<br>

# FASE 3
<br>
12. MoveAndRevealObjects<br>
Controla um inimigo que se move para um alvo, revela objetos e inicia combates ao chegar.<br>

Funções:<br>
Movimento em direção ao alvo com transição para animação de combate.<br>
Revela objetos ao chegar.<br>
Aplica dano a jogadores próximos com detecção de área.<br>

```C#
using UnityEngine;

public class MoveAndRevealObjects : MonoBehaviour
{
    public Transform target; // Ponto para o inimigo se mover
    public float speed = 5f; // Velocidade de movimento
    public GameObject[] objectsToReveal; // Objetos revelados ao chegar
    public Animator animator; // Controlador de animações
    public int dano = 10; // Dano causado ao jogador
    public float tempoEntreAtaques = 1.5f; // Intervalo entre ataques
    public float raioDeAtaque = 2f; // Raio de ataque do inimigo
    public LayerMask layerJogador; // Layer para identificar o jogador

    private bool hasReachedDestination = false; // Se chegou ao destino
    private float proximoAtaque; // Controle do tempo de ataque

    private void Start()
    {
        if (animator != null)
        {
            animator.SetBool("correndo", true);
        }

        foreach (var obj in objectsToReveal)
        {
            obj.SetActive(false);
        }
    }

    private void Update()
    {
        if (!hasReachedDestination && target != null)
        {
            // Movimento até o destino
            Vector3 direction = (target.position - transform.position).normalized;
            transform.position = Vector3.MoveTowards(transform.position, target.position, speed * Time.deltaTime);

            // Verifica se chegou ao destino
            if (Vector3.Distance(transform.position, target.position) < 0.1f)
            {
                hasReachedDestination = true;

                if (animator != null)
                {
                    animator.SetBool("correndo", false);
                    animator.SetBool("briga", true); // Ativa a animação de luta
                }

                foreach (var obj in objectsToReveal)
                {
                    obj.SetActive(true);
                }

                transform.Rotate(0, 180f, 0);
            }
        }

        // Lógica de combate
        if (hasReachedDestination)
        {
            DetectarEAtacarJogador();
        }
    }

    private void DetectarEAtacarJogador()
    {
        // Detectar jogadores dentro do raio de ataque
        Collider[] jogadores = Physics.OverlapSphere(transform.position, raioDeAtaque, layerJogador);

        foreach (var jogador in jogadores)
        {
            var vidaJogador = jogador.GetComponent<VidaJogador>();

            if (vidaJogador != null && Time.time >= proximoAtaque)
            {
                if (animator != null)
                {
                    animator.SetBool("lutando", true); // Ativa a animação de luta
                }

                vidaJogador.TomarDano(dano); // Causa dano ao jogador
                proximoAtaque = Time.time + tempoEntreAtaques; // Define o tempo do próximo ataque
            }
        }
    }

    private void OnDrawGizmosSelected()
    {
        // Desenhar o raio de ataque no editor
        Gizmos.color = Color.red;
        Gizmos.DrawWireSphere(transform.position, raioDeAtaque);
    }
}
```
<br>
13. RestartSceneOnTrigger<br>
Reinicia a cena quando o jogador colide com um objeto específico.<br>

Função Principal:<br>
Detecta colisões e reinicia a cena atual.<br>

```C#
using UnityEngine;
using UnityEngine.SceneManagement;

public class RestartSceneOnTrigger : MonoBehaviour
{
    public string targetTag = "Obstacle"; // Tag do objeto que acionará a reinicialização da cena

    void OnTriggerEnter(Collider other)
    {
        // Verifica se o jogador colidiu com o objeto com a tag especificada
        if (other.CompareTag(targetTag))
        {
            // Reinicia a cena atual
            SceneManager.LoadScene(SceneManager.GetActiveScene().name);
        }
    }
}

```
<br>
14. FimFase3<br>
Gerencia o final da terceira fase.<br>

Funções:<br>
Verifica a vida do inimigo.<br>
Alterna câmeras e ativa animação de vitória do jogador ao fim da fase.<br>

````C#
using System.Collections;
using System.Collections.Generic;
using UnityEngine;

public class FimFase3 : MonoBehaviour
{
    public GameObject player; // Referência ao jogador
    public GameObject[] camera;

    // Update is called once per frame
    void Update()
    {
        Fimdafase();
    }
    private void Fimdafase()
    {
        if (GetComponent<Inimigo>().VidaInimigo <= 0)
        {
            camera[0].SetActive(false);
            camera[1].SetActive(true);
            player.GetComponent<Animator>().SetBool("dancando", true);
        }



    }
}

```



 




