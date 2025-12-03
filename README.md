# Comparativo de Implementação: Semaphore vs. ReentrantLock

Este documento compara duas abordagens de controle de concorrência em Java: `Carro.java` (usando Semáforo) e `CarroLock.java` (usando Lock Reentrante).

### `Carro.java` (Uso de Semaphore)
* **Controle de Permissões:** Utiliza a classe `Semaphore` com 10 permissões compartilhadas entre todas as threads.
* **Acesso Concorrente:** Permite que até 10 carros acessem o recurso simultaneamente.
* **Simulação:** Representa corretamente um cenário com número limitado de vagas.
* **Funcionamento:** O semáforo controla o acesso de forma centralizada e sincronizada.

### `CarroLock.java` (Uso de ReentrantLock)
* **Escopo do Lock:** Utiliza `ReentrantLock`, porém o lock é instanciado dentro da própria thread.
* **Falha no Controle:** O lock não é compartilhado entre as threads, o que elimina o controle de acesso ao recurso comum.
* **Comportamento:** As threads executam sem limitação simultânea.
* **Simulação:** Não reproduz um cenário de vagas limitadas, pois não há disputa real pelo mesmo recurso de bloqueio.

---

### Conclusão

O código **`Carro.java`** implementa corretamente a limitação de acessos simultâneos por meio de um semáforo compartilhado, simulando efetivamente um estacionamento com número restrito de vagas.

Em contrapartida, o código **`CarroLock.java`** não controla o acesso de forma coletiva. Como cada thread instancia e utiliza seu próprio lock, todas executam sem restrições de concorrência.