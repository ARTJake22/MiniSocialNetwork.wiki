<html>
<body>
<!--StartFragment--><b style="font-weight:normal;" id="docs-internal-guid-a3a00511-7fff-ef54-39ae-7c8130785d6c"><p dir="ltr" style="line-height:1.38;margin-top:12pt;margin-bottom:12pt;"><span style="font-size:11pt;font-family:Arial,sans-serif;color:#000000;background-color:transparent;font-weight:700;font-style:normal;font-variant:normal;text-decoration:none;vertical-align:baseline;white-space:pre;white-space:pre-wrap;">Hash Table for storing users.</span><span style="font-size:11pt;font-family:Arial,sans-serif;color:#000000;background-color:transparent;font-weight:400;font-style:normal;font-variant:normal;text-decoration:none;vertical-align:baseline;white-space:pre;white-space:pre-wrap;"><br /></span><span style="font-size:11pt;font-family:Arial,sans-serif;color:#000000;background-color:transparent;font-weight:400;font-style:normal;font-variant:normal;text-decoration:none;vertical-align:baseline;white-space:pre;white-space:pre-wrap;"><br /></span><span style="font-size:11pt;font-family:Arial,sans-serif;color:#000000;background-color:transparent;font-weight:400;font-style:normal;font-variant:normal;text-decoration:none;vertical-align:baseline;white-space:pre;white-space:pre-wrap;">Users are stored in a custom hash table which is keyed by username. The value being a User object. Two primary collision resolution methods were considered:</span></p><ul style="margin-top:0;margin-bottom:0;padding-inline-start:48px;"><li dir="ltr" style="list-style-type:disc;font-size:11pt;font-family:Arial,sans-serif;color:#000000;background-color:transparent;font-weight:400;font-style:normal;font-variant:normal;text-decoration:none;vertical-align:baseline;white-space:pre;" aria-level="1"><p dir="ltr" style="line-height:1.38;margin-top:12pt;margin-bottom:0pt;" role="presentation"><span style="font-size:11pt;font-family:Arial,sans-serif;color:#000000;background-color:transparent;font-weight:400;font-style:normal;font-variant:normal;text-decoration:none;vertical-align:baseline;white-space:pre;white-space:pre-wrap;">Separate chaining: Each bucket contains a list of entries with keys and values that hash to the same index.</span><span style="font-size:11pt;font-family:Arial,sans-serif;color:#000000;background-color:transparent;font-weight:400;font-style:normal;font-variant:normal;text-decoration:none;vertical-align:baseline;white-space:pre;white-space:pre-wrap;"><br /><br /></span></p></li><li dir="ltr" style="list-style-type:disc;font-size:11pt;font-family:Arial,sans-serif;color:#000000;background-color:transparent;font-weight:400;font-style:normal;font-variant:normal;text-decoration:none;vertical-align:baseline;white-space:pre;" aria-level="1"><p dir="ltr" style="line-height:1.38;margin-top:0pt;margin-bottom:12pt;" role="presentation"><span style="font-size:11pt;font-family:Arial,sans-serif;color:#000000;background-color:transparent;font-weight:400;font-style:normal;font-variant:normal;text-decoration:none;vertical-align:baseline;white-space:pre;white-space:pre-wrap;">Open addressing (linear probing): Collisions are resolved by searching for the next free slot in the table.</span></p></li></ul><div dir="ltr" style="margin-left:36pt;" align="left">



<img width="580" height="184" alt="image" src="https://github.com/user-attachments/assets/db311b0e-a402-48aa-a040-872f4bd93b01" />





Custom Sorted List (MySet) for Followers/Following

Each user’s social connections are stored in a custom MySet class, which uses a sorted list and  bisect to commit binary search operations.

Operations and Time Complexity:

<img width="629" height="163" alt="image" src="https://github.com/user-attachments/assets/60dce84c-4d57-4eff-8290-115985f6b51d" />


Posts Storage
- Each user maintains a list of posts. 
Alternatives considered:


List: Append operations are O(1) on average and retrieval of posts is simple and efficient.
Linked list: Insertions are O(1) if they’re at the start or end but retrieval is O(n).
Heap/Priority Queue: Considered if posts were to be sorted by timestamp for feed generation - ended up sorting them using merge sort with the followed users/current user.


Decision: A list was chosen for simplicity, with feed generation handled by merging posts from followed users. Since feeds are generated dynamically, the O(n) complexity of iterating over multiple lists is acceptable given the expected scale of the project.



</div><p dir="ltr" style="line-height:1.38;margin-top:0pt;margin-bottom:0pt;"><span style="font-size:11pt;font-family:Arial,sans-serif;color:#000000;background-color:transparent;font-weight:400;font-style:normal;font-variant:normal;text-decoration:none;vertical-align:baseline;white-space:pre;white-space:pre-wrap;"><br /></span></p></b><br class="Apple-interchange-newline"><!--EndFragment-->
</body>
</html>