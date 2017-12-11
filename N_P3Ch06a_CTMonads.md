>_Markdown of literate Haskell program. Program source:_ [/src/CTNotes/P3Ch06a_CTMonads.lhs](../blob/master/src/CTNotes/P3Ch06a_CTMonads.lhs)

__Work in progress__  

```Haskell
 module CTNotes.P3Ch06a_CTMonads where
```

Eta/return viewed as Identity :~> m, naturality condition: 
```
return . f ≡ fmap f . return
```
Mu/join viewed as m :.: m :~> m, naturality condition: 

```
join . fmap (fmap f) ≡ fmap f . join
```

Laws:
```
join . fmap join     ≡ join . join
join . fmap return   ≡ join . return ≡ id

```
