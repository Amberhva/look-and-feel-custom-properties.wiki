## 🌑 Waarom Custom Properties?
Custom Properties wordt gebruikt zodat code in je stylesheet niet herhaald. Custom properties helpen ook 

```ruby
:root{
    --red: #FF0000;
    --dark-color: #ce0000;
    --black: #000000;
    --light-color: #666;
    --border: .1rem solid rgba(0,0,0,.1);
    --border-hover: .1rem solid var(--black);
    --box-shadow:0 .5rem 1rem rgba(0,0,0,.1);
}
```

```ruby
.heading span{
    font-size: 3rem;
    padding: .5rem 2rem;
    color: var(--black);
    background: #fff;
}

.btn{
    margin-top: 1rem;
    display: inline-block;
    padding: .9rem 3rem;
    border-radius: .5rem;
    color: #fff;
    background: var(--red);
    font-size: 1.7rem;
    cursor: pointer;
    font-weight: 500;
}
```