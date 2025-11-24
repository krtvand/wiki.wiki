### [System design interview](system_design)

#### Sources
(Coding Interview University [334k stars])[https://github.com/jwasham/coding-interview-university?tab=readme-ov-file#final-review]

### Виды сортировок:
https://habr.com/ru/post/188010/
#### Нотация асимптотического роста

(О — большое) — верхняя граница, в то время как (Омега — большое) — нижняя граница. Тета требует как (О — большое), так и (Омега — большое), поэтому она является точной оценкой (она должна быть ограничена как сверху, так и снизу). К примеру, алгоритм требующий Ω (n logn) требует не менее n logn времени, но верхняя граница не известна. Алгоритм требующий Θ (n logn) предпочтительнее потому, что он требует не менее n logn (Ω (n logn)) и не более чем n logn (O(n logn)).
f(x)=Θ(g(n)) означает, что f растет так же как и g когда n стремится к бесконечности. Другими словами, скорость роста f(x) асимптотически пропорциональна скорости роста g(n).
f(x)=O(g(n)). Здесь темпы роста не быстрее, чем g (n). O большое является наиболее полезной, поскольку представляет наихудший случай.

В Python используется Timsort - hybrid stable sorting algorithm, derived from merge sort and insertion sort, designed to perform well on many kinds of real-world data.

### Виды индексов БД
https://habr.com/ru/post/102785/

#### B-Tree

Семейство B-Tree индексов — это наиболее часто используемый тип индексов, организованных как сбалансированное дерево, упорядоченных ключей. Они поддерживаются практически всеми СУБД как реляционными, так нереляционными, и практически для всех типов данных.

Так как большинство, наверное, их хорошо знает(или могут прочесть о них например, здесь), то единственное, что, пожалуй, следует здесь отметить, это то, что данный тип индекса оптимален для множества с хорошим распределением значений и высокой мощностью(cardinality-количество уникальных значений). 

#### HASH

Hash-индексы были предложены Артуром Фуллером, и предполагают хранение не самих значений, а их хэшей, благодаря чему уменьшается размер(а, соответственно, и увеличивается скорость их обработки) индексов из больших полей. Таким образом, при запросах с использованием HASH-индексов, сравниваться будут не искомое со значения поля, а хэш от искомого значения с хэшами полей.
Из-за нелинейнойсти хэш-функций данный индекс нельзя сортировать по значению, что приводит к невозможности использования в сравнениях больше/меньше и «is null». Кроме того, так как хэши не уникальны, то для совпадающих хэшей применяются методы разрешения коллизий.



### Hash таблицы
#### Методы разрешения коллизий

##### Метод цепочек

Разрешение коллизий при помощи цепочек.
Каждая ячейка массива H является указателем на связный список (цепочку) пар ключ-значение, соответствующих одному и тому же хеш-значению ключа. Коллизии просто приводят к тому, что появляются цепочки длиной более одного элемента.

Операции поиска или удаления элемента требуют просмотра всех элементов соответствующей ему цепочки, чтобы найти в ней элемент с заданным ключом. Для добавления элемента нужно добавить элемент в конец или начало соответствующего списка и в случае, если коэффициент заполнения станет слишком велик, увеличить размер массива H и перестроить таблицу.

При предположении, что каждый элемент может попасть в любую позицию таблицы H с равной вероятностью и независимо от того, куда попал любой другой элемент, среднее время работы операции поиска элемента составляет Θ(1 + α), где α — коэффициент заполнения таблицы.

##### Открытая адресация

Пример хеш-таблицы с открытой адресацией и линейным пробированием, получающейся при вставке элементов в левой колонке сверху вниз.
В массиве H хранятся сами пары ключ-значение. Алгоритм вставки элемента проверяет ячейки массива H в некотором порядке до тех пор, пока не будет найдена первая свободная ячейка, в которую и будет записан новый элемент. Этот порядок вычисляется на лету, что позволяет сэкономить на памяти для указателей, требующихся в хеш-таблицах с цепочками.

Последовательность, в которой просматриваются ячейки хеш-таблицы, называется последовательностью проб. В общем случае, она зависит только от ключа элемента, то есть это последовательность h0(x), h1(x), …, hn — 1(x), где x — ключ элемента, а hi(x) — произвольные функции, сопоставляющие каждому ключу ячейку в хеш-таблице. Первый элемент в последовательности, как правило, равен значению некоторой хеш-функции от ключа, а остальные считаются от него одним из приведённых ниже способов. Для успешной работы алгоритмов поиска последовательность проб должна быть такой, чтобы все ячейки хеш-таблицы оказались просмотренными ровно по одному разу.

Алгоритм поиска просматривает ячейки хеш-таблицы в том же самом порядке, что и при вставке, до тех пор, пока не найдется либо элемент с искомым ключом, либо пока не будет достигнут конец списка. Ошибочно представление, что следует искать до первой свободной ячейки, так как возможно, что элемент из этой ячейки был удален, а искомый элемент находится далее.

Удаление элементов в такой схеме несколько затруднено. Обычно поступают так: заводят булевый флаг для каждой ячейки, помечающий, удален элемент в ней или нет. Тогда удаление элемента состоит в установке этого флага для соответствующей ячейки хеш-таблицы, но при этом необходимо модифицировать процедуру поиска существующего элемента так, чтобы она считала удалённые ячейки занятыми, а процедуру добавления — чтобы она их считала свободными и сбрасывала значение флага при добавлении.

### How does HTTPS works?
HTTPS (HTTP Secure) was introduced to ensure security. It uses symmetric encryption algorithms like AES or 3DES to encrypt the transferred messages. HTTPS also uses asymmetric encryption to negotiate session keys between the server and client. This means that the server and client use asymmetric encryption to agree on a common session key which is then used for symmetric encryption to encode the data. When a client wants to establish a secure connection with a server, it initiates the process by establishing a TCP connection. The server then sends its certificate to the client, and the client encrypts the session key using the server's public key. HTTPS also provides an additional security feature by allowing session key negotiation during an existing session. This minimizes the risk of hijacking of session keys and ensures the security of data transmission.   In summary, HTTPS ensures security during data transmission by using symmetric encryption algorithms for fast encoding of data and asymmetric encryption to negotiate session keys and avoid man-in-the-middle attacks.


### CAP theorem
The CAP theorem is a fundamental concept in distributed systems. It states that it's impossible to achieve all three of the following properties simultaneously: consistency, availability and partition tolerance. For instance, if your system must always be consistent, it can only provide high availability if there are no network partitions. This type of system is known as a CA system. One example of a CA system is Postgresql with just one master node.  

### How to generate globally unique IDs?

One of the most straightforward methods to generate IDs is to use a counter, such as an auto-increment ID from a database like PostgreSQL or MySQL. However, relying on a single counter can lead to a single point of failure and low availability. To overcome this issue, we can distribute the counter across multiple databases or "shards" to improve availability. However, this method does not guarantee the order of the generated IDs
Another option is to use UUIDs, which provide a reliable way to obtain unique IDs. However, these IDs cannot be sorted by the time of creation.
To obtain sortable IDs without relying on a single point of failure, we can create a distributed ID generator. We can achieve this by creating multiple services or "shards," each with its own counter and shard ID. These services will return a value that is composed of three parts: timestamp, shard ID, and the latest value from the counter. To request an ID for a specific user, the application can match the user ID to the corresponding shard ID. This approach ensures that we always get an increasing ID for the same user, which can be sorted by the timestamp of creation.

refs: https://medium.com/@sandeep4.verma/system-design-distributed-global-unique-id-generation-d6a440cc8e5

### How does Twitter work?
I have read several articles about the architecture of Twitter. They describe services for creating users' timelines, as well as push and search services. Each service processes a user's tweet independently. When user writes twit, each service proces it independently:
- The search service tokenizes the tweet to ensure fast search
- While the push service sends the necessary notifications to mobile applications or through SMS.
- The timeline service updates a precomputed list of the latest tweets for active users.
Let's discuss the timeline service in more detail. For users, it is important to receive a list of the latest tweets quickly. Therefore, Twitter makes computations at the time the tweet comes in, rather than at the time the user requests their timeline.

The main challenge in Twitter's architecture is that some users have an extremely large number of followers. This can result in delays in delivering tweets. As a result, replies to tweets may appear before the original tweets themselves.

### What is SNI
SNI (Server Name Indication) is an extension of the TLS protocol that allows a client to specify the domain name of the server it is trying to connect to.

Whithout SNI we should have a separate IP address for each domain name. Or we can use a wildcard certificate for each domain like *.example.com and *.example.org. 
https://nginx.org/en/docs/http/configuring_https_servers.html

tags: #https, #sni, #tls, #ssl
