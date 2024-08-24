
The below algorithm (Algorithm 1), describes how the CNL tree is constructed. The starting node represents the input concept or the starting position.
This initial node is then expanded (linked) with additional nodes, based on the traversal. After the construction is completed, traversing the constructed node (Algorithm 2) results in the verbalized output.

## Algorithm 1: Construct CNL Tree

1: **procedure** `build_cnl_tree`(`start_node`, `vocabulary`, `collected_triples`, `instance_stats`)  
2: &nbsp;&nbsp;&nbsp;&nbsp;**sparql_query** ← **build** SPARQL query for `start_node`'s path  
3: &nbsp;&nbsp;&nbsp;&nbsp;**query_results** ← **execute** query on graph  
4: &nbsp;&nbsp;&nbsp;&nbsp;**is_normalized** ← **False**  
5: &nbsp;&nbsp;&nbsp;&nbsp;**for** **each** `pattern` in `patterns` **do**  
6: &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;**if** `pattern.check(query_results)` **then**  
7: &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;**query_results** ← `pattern.normalize(start_node, collected_triples)`  
8: &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;**is_normalized** ← **True**  
9: &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;**instance_stats.patterns_evaluated** ← **instance_stats.patterns_evaluated** + 1  
10: &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;**break**  
11: &nbsp;&nbsp;&nbsp;&nbsp;**end if**  
12: &nbsp;&nbsp;&nbsp;&nbsp;**end for**  
13: &nbsp;&nbsp;&nbsp;&nbsp;**start_node.display_label** ← **vocabulary.get_class_label(start_node.concept)**  
14: &nbsp;&nbsp;&nbsp;&nbsp;**for** **each** `(predicate, object_node)` in `query_results` **do**  
15: &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;**predicate_label** ← **vocabulary.get_relationship_label(predicate)**  
16: &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;**if** `predicate_label` = **Vocabulary.IGNORE_VALUE** **then**  
17: &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;**collected_triples.append**(`(start_node.concept, predicate, object_node)`)  
18: &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;**continue**  
19: &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;**next_node** ← **create** `VerbalizationNode` for `object_node`  
20: &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;**new_edge** ← **create** `VerbalizationEdge` (`predicate`, `next_node`)  
21: &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;**new_edge.display_label** ← `predicate_label`  
22: &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;**start_node.add_edge**(`new_edge`)  
23: &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;**collected_triples.append**(`(start_node.concept, predicate, next_node.concept)`)  
24: &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;**instance_stats.relationship_counter[predicate]** ← **instance_stats.relationship_counter[predicate]** + 1  
25: &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;**if** `object_node` is **URIRef** **then**  
26: &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;**object_display_label** ← **vocabulary.get_class_label(object_node)**  
27: &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;**else if** `object_node` is **Literal** **then**  
28: &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;**object_display_label** ← `object_node.toPython()`  
29: &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;**else if** `object_node` is **BNode** **then**  
30: &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;**build_cnl_tree**(`next_node`, `vocabulary`, `collected_triples`, `instance_stats`)  
31: &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;**continue**  
32: &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;**else**  
33: &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;**object_display_label** ← **None**  
34: &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;**end if**  
35: &nbsp;&nbsp;&nbsp;&nbsp;**next_node.display_label** ← `object_display_label`  
36: &nbsp;&nbsp;&nbsp;&nbsp;**end for**  
37: **end procedure**


## Algorithm 2: Verbalize Node

1: **procedure** `verbalize`
2: &nbsp;&nbsp;&nbsp;&nbsp;**sentences** ← **create** empty list  
3: &nbsp;&nbsp;&nbsp;&nbsp;**for each** `edge` in `self.references` **do**  
4: &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;**sentence** ← **call** `edge.verbalize().strip()`  
5: &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;**append** `sentence` to **sentences**  
6: &nbsp;&nbsp;&nbsp;&nbsp;**display_label** ← **self.display**  
7: &nbsp;&nbsp;&nbsp;&nbsp;**if** `is_blank_node(self.concept)` **then**  
8: &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;**display_label** ← **empty string**  
9: &nbsp;&nbsp;&nbsp;&nbsp;**if** `length(sentences)` ≥ 2 **then**  
10: &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;**next_text** ← **combine** sentences with `, and ` and wrap in parentheses  
11: &nbsp;&nbsp;&nbsp;&nbsp;**else if** `length(sentences)` = 1 **then**  
12: &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;**next_text** ← **first item** in sentences  
13: &nbsp;&nbsp;&nbsp;&nbsp;**else**  
14: &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;**next_text** ← **empty string**  
15: &nbsp;&nbsp;&nbsp;&nbsp;**if** `is_vowel(display_label[0])` **then**  
16: &nbsp;&nbsp;**indefinite_article** ← **'an '**  
17: &nbsp;&nbsp;&nbsp;&nbsp;**else**  
18: &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;**indefinite_article** ← **'a '**  
19: &nbsp;&nbsp;&nbsp;&nbsp;**return** `indefinite_article + display_label + next_text`  
20: **end procedure**  

