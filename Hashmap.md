HashMap stores data as key-value pairs and internally maintains an array of buckets where each bucket stores Node objects. Each Node contains the hash, key, value, and reference to the next node.

Whenever we call put(key, value), HashMap first calculates the hash code of the key using the hashCode() method. It then performs an additional hash calculation and computes the bucket index using (n - 1) & hash, where n is the table size.

If the calculated bucket is empty, a new node is inserted directly. If another node already exists in that bucket, a collision occurs. HashMap then compares keys using equals(). If the key already exists, the value is updated; otherwise, a new node is added. Before Java 8, collisions were handled using a linked list. From Java 8 onwards, if a bucket contains more than 8 nodes and the table size is at least 64, the linked list is converted into a Red-Black Tree to improve lookup performance from O(n) to O(log n).

During get(key), HashMap again calculates the hash and bucket index, goes directly to the corresponding bucket, compares keys using equals(), and returns the associated value if found.
