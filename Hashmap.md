**Notebook-**
HashMap stores data as key-value pairs and internally maintains an array of buckets where each bucket stores Node objects. Each Node contains the hash, key, value, and reference to the next node.

Whenever we call put(key, value), HashMap first calculates the hash code of the key using the hashCode() method. It then performs an additional hash calculation and computes the bucket index using (n - 1) & hash, where n is the table size.

If the calculated bucket is empty, a new node is inserted directly. If another node already exists in that bucket, a collision occurs. HashMap then compares keys using equals(). If the key already exists, the value is updated; otherwise, a new node is added. Before Java 8, collisions were handled using a linked list. From Java 8 onwards, if a bucket contains more than 8 nodes and the table size is at least 64, the linked list is converted into a Red-Black Tree to improve lookup performance from O(n) to O(log n).

During get(key), HashMap again calculates the hash and bucket index, goes directly to the corresponding bucket, compares keys using equals(), and returns the associated value if found.


**Notebook-**
Why override both equals() and hashCode()?

HashMap uses both hashCode() and equals() while storing and retrieving objects. First, it calculates the hash code to determine the bucket index. Once it reaches the correct bucket, it uses equals() to compare the actual keys.

If we override only equals() and not hashCode(), two logically equal objects may generate different hash codes, causing them to be placed in different buckets. As a result, HashMap will never compare them using equals(), leading to duplicate keys and incorrect retrieval.

Therefore, Java's contract states that if two objects are equal according to equals(), they must return the same hashCode(). This ensures both objects are stored in the same bucket, where equals() can correctly identify them as equal.
**
Why doesn't HashMap directly call equals() on every key?**
If HashMap starts calling equals() on every key, then it has to compare the incoming key with every existing key one by one. That becomes a linear search with O(n) complexity, defeating the whole purpose of HashMap.
**
Notebook**
Golden Line

Ye notebook me likh lo.

HashMap does not call equals() on every key because that would require a linear search (O(n)). Instead, it first uses hashCode() to narrow down the search to a single bucket and then uses equals() only within that bucket. This is what gives HashMap its average O(1) lookup performance.
