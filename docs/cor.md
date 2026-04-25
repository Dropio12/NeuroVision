
| Motif visuel du Type | Signification à l'examen | Exemple d'origine |
| :--- | :--- | :--- |
| `('a -> 'b) -> 'a -> 'b` | **Fonction de rappel (Callback) / CPS :** Une fonction qui prend une autre fonction en argument et l'applique à une valeur. | `k (n1 + n2)` en CPS. |
| `< m1 : type; ... >` | **Type d'objet ouvert :** Accepte *n'importe quel objet* qui possède *au moins* la méthode `m1` (Polymorphisme structurel). | `let f o = o#m1` |
| `< m1 : type >` | **Type d'objet fermé :** Accepte *strictement* un objet qui possède *uniquement* la méthode `m1`. | `(o :> < m1 : type >)` |
| `(< m : 'a; .. > as 'a)` | **Type d'objet récursif :** La méthode `m` retourne un objet qui a *exactement le même type* que l'objet courant (souvent via `{< >}`). | `method m = {< x = x+1 >}` |
| `('a Lazy.t)` | **Promesse paresseuse :** Une expression congelée qui n'a pas encore été évaluée. S'évalue avec `Lazy.force`. | `lazy (x + 1)` |
| Fonction / Type | Signature complète (Type) | Rôle à l'examen |
| :--- | :--- | :--- |
| **`'a stream`** (ou `Stm.t`) | `Empty \| Cons of 'a Lazy.t * 'a stream Lazy.t` | Définition classique d'un flot. Le premier élément et le reste sont congelés. |
| **`force`** | `'a Lazy.t -> 'a` | Décongèle une expression paresseuse et mémorise son résultat. |
| **`build`** | `('a -> 'a) -> 'a -> 'a stream` | Générateur infini : crée un flot `[x; f(x); f(f(x)); ...]`. |
| **`peak`** | `int -> 'a stream -> 'a list` | Force l'évaluation des `n` premiers éléments et les retourne en liste. |
| **`map`** (sur flot) | `('a -> 'b) -> 'a stream -> 'b stream` | Applique une fonction paresseusement sur tous les éléments d'un flot. |
| Fonction / Opérateur | Signature complète (Type) | Rôle à l'examen |
| :--- | :--- | :--- |
| **`Oo.copy`** | `(< .. > as 'a) -> 'a` | Clone physiquement un objet. Retourne un objet du *même type* que l'original. |
| **`{< ... >}`** | *(Syntaxe interne)* | Retourne une copie de l'objet courant (`self`) en modifiant certaines variables d'instances. Idéal pour les objets immuables. |
| **`:>`** | `(obj :> type_restreint)` | **Coercion (Up-casting) :** Force un objet à masquer certaines de ses méthodes pour s'adapter à une interface plus restreinte. |
| **`class type`** | `class type nom = object ... end` | Déclare explicitement une interface / un type d'objet (Signature de classe). |
| Fonction / Type | Signature complète (Type) | Rôle à l'examen |
| :--- | :--- | :--- |
| **`Domain.spawn`** | `(unit -> 'a) -> 'a Domain.t` | Crée un nouveau fil d'exécution matériel (vrai parallélisme 1:1). |
| **`Domain.join`** | `'a Domain.t -> 'a` | Bloque le domaine courant jusqu'à ce que le domaine enfant termine. |
| **`Task.pool`** | `type pool` | Type abstrait représentant la réserve de cœurs. |
| **`Task.setup_pool`** | `~num_domains:int -> unit -> pool` | Initialise la réserve de domaines (à faire une seule fois). |
| **`Task.run`** | `pool -> (unit -> 'a) -> 'a` | Exécute la fonction principale et gère l'ordonnancement interne du pool. |
| **`Task.async`** | `pool -> (unit -> 'a) -> 'a promise` | Lance un calcul parallèle dans le pool. Retourne une promesse. |
| **`Task.await`** | `pool -> 'a promise -> 'a` | Attend le résultat de la promesse calculée par `async`. |
| **`Task.parallel_for`** | `~start:int -> ~finish:int -> ~body:(int -> unit) -> pool -> unit` | Parallélise automatiquement les itérations d'une boucle for. |
| Fonction / Type | Signature complète (Type) | Rôle à l'examen |
| :--- | :--- | :--- |
| **`'a Chan.t`** | `type 'a t` | Canal de communication typé pour transporter des valeurs `'a`. |
| **`Chan.make_bounded`** | `int -> 'a t` | Crée un canal avec un tampon. Si taille = 0, c'est un canal synchrone (Rendez-vous). |
| **`Chan.send`** | `'a t -> 'a -> unit` | Pousse une valeur dans le canal (bloque si le tampon est plein). |
| **`Chan.recv`** | `'a t -> 'a` | Retire une valeur du canal (bloque si le canal est vide). |
| Fonction / Type | Signature complète (Type) | Rôle à l'examen |
| :--- | :--- | :--- |
| **`Mutex.create`** | `unit -> Mutex.t` | Crée un verrou exclusif classique. |
| **`Mutex.protect`** | `Mutex.t -> (unit -> 'a) -> 'a` | Acquiert le verrou, exécute la fonction, et garantit le déverrouillage (même si exception). |
| **`Atomic.make`** | `'a -> 'a Atomic.t` | Crée une référence atomique *Lock-Free* (sans verrou bloquant). |
| **`Atomic.fetch_and_add`** | `int Atomic.t -> int -> int` | Addition indivisible au niveau processeur. Retourne l'ancienne valeur. |
| **`Atomic.compare_and_set`**| `'a Atomic.t -> 'a -> 'a -> bool`| Le "Tir unique" (CAS) : remplace la valeur uniquement si elle n'a pas été altérée par un autre cœur entre temps. |
| **`Semaphore.Counting.make`** | `int -> Semaphore.Counting.t` | Crée un guichet limitant l'accès concurrent (capacité de `N` jetons). |
| **`Semaphore.Counting.acquire`**| `Semaphore.Counting.t -> unit` | Prend un jeton (Bloque si aucun jeton disponible). |