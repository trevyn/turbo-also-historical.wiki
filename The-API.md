```svelte
<script>

 // WIP!

 import Embed, { t } from "@turbo-lang/t"; 

 t.setItem(key, value);  // Exactly like localStorage API, but scoped to this individual card
 t.getItem(key);
 t.removeItem(key);
 t.clear();

 assert(t.ver(qaCardId, "@turbo-lang/card-qa", "^0"));  // assert semver of a "type" of target card
 assert(t.ver(noteCardId, "@turbo-lang/card-note", "^0"));
 t.call(cardId).cardMethod(...);

 t.go(cardId);  // -> Result // could fail if i.e. card not found. should let the user choose new destination

</script>

<Embed {cardId} {...cardProps} />  // Svelte component
```