<!doctype html>
<html lang="pt-BR">
<head>
  <meta charset="utf-8" />
  <meta name="viewport" content="width=device-width, initial-scale=1" />
  <title>Só App Tudo Baratinho</title>
  <meta name="description" content="Loja simples - Só App Tudo Baratinho" />
  <style>
    :root{
      --red:#c8001a; /* tom vermelho principal */
      --white:#ffffff;
      --muted:#f6f6f6;
      --shadow: 0 6px 18px rgba(200,0,0,0.08);
      --maxw:1100px;
      font-family: Inter, system-ui, -apple-system, "Segoe UI", Roboto, "Helvetica Neue", Arial;
    }
    *{box-sizing:border-box}
    body{margin:0;background:var(--muted);color:#222}
    .wrap{max-width:var(--maxw);margin:20px auto;padding:16px}

    /* Header */
    header{display:flex;align-items:center;justify-content:space-between;background:var(--red);color:var(--white);padding:12px 16px;border-radius:10px}
    .brand{display:flex;align-items:center;gap:12px}
    .logo{width:44px;height:44px;border-radius:8px;background:var(--white);display:flex;align-items:center;justify-content:center;color:var(--red);font-weight:700}
    .title{font-size:18px;font-weight:700}

    /* Main layout */
    .main{display:grid;grid-template-columns:1fr 340px;gap:18px;margin-top:18px}
    @media(max-width:900px){.main{grid-template-columns:1fr}.cart-panel{order:2}}

    /* Products */
    .products{display:grid;grid-template-columns:repeat(3,1fr);gap:14px}
    @media(max-width:900px){.products{grid-template-columns:repeat(2,1fr)}}
    @media(max-width:520px){.products{grid-template-columns:1fr}}
    .card{background:var(--white);border-radius:12px;padding:12px;box-shadow:var(--shadow);display:flex;flex-direction:column}
    .thumb{height:160px;background:linear-gradient(135deg, #f3f3f3, #fafafa);border-radius:8px;display:flex;align-items:center;justify-content:center;color:#999;font-weight:600}
    .meta{padding:8px 0;flex:1}
    .name{font-weight:600;margin-bottom:6px}
    .price{font-size:18px;color:var(--red);font-weight:700}
    .actions{display:flex;gap:8px;margin-top:8px}
    button{cursor:pointer;border:0;padding:8px 10px;border-radius:8px;font-weight:600}
    .btn-add{background:var(--red);color:var(--white)}
    .btn-info{background:#fff;border:1px solid #eee}

    /* Cart */
    .cart-panel{background:var(--white);padding:14px;border-radius:12px;box-shadow:var(--shadow);height:fit-content;position:sticky;top:20px}
    .cart-head{display:flex;align-items:center;justify-content:space-between;border-bottom:1px dashed #eee;padding-bottom:10px}
    .cart-items{max-height:420px;overflow:auto;margin-top:10px}
    .cart-row{display:flex;gap:10px;align-items:center;padding:8px 0;border-bottom:1px solid #fafafa}
    .cart-row img{width:56px;height:56px;object-fit:cover;border-radius:8px}
    .qty{display:flex;gap:6px;align-items:center}
    .qty button{width:28px;height:28px;padding:0;border-radius:6px}

    .checkout{margin-top:12px}
    .total{display:flex;justify-content:space-between;align-items:center;font-weight:800;font-size:18px;margin-top:8px}
    .empty{color:#888;padding:24px;text-align:center}

    /* Floating cart button for mobile */
    .fab{position:fixed;right:18px;bottom:18px;background:var(--red);color:var(--white);width:56px;height:56px;border-radius:999px;display:flex;align-items:center;justify-content:center;font-weight:800;box-shadow:0 10px 30px rgba(200,0,0,0.2)}

    footer{margin-top:18px;text-align:center;color:#666;font-size:13px}
  </style>
</head>
<body>
  <div class="wrap">
    <header>
      <div class="brand">
        <div class="logo">S</div>
        <div>
          <div class="title">Só App Tudo Baratinho</div>
          <div style="font-size:12px;opacity:.9">Produtos com preço justo — faça seu pedido</div>
        </div>
      </div>
      <div style="display:flex;align-items:center;gap:12px">
        <div id="cartCount" style="background:rgba(255,255,255,0.15);padding:8px 12px;border-radius:8px">Carrinho: 0</div>
        <button id="openCart" style="background:var(--white);color:var(--red);padding:8px 12px;border-radius:8px;font-weight:700">Ver Carrinho</button>
      </div>
    </header>

    <main class="main">
      <section>
        <div style="display:flex;justify-content:space-between;align-items:center;margin-bottom:10px">
          <h2 style="margin:0">Produtos</h2>
          <input id="search" placeholder="Buscar produto" style="padding:10px;border-radius:8px;border:1px solid #eee;min-width:180px" />
        </div>

        <div id="products" class="products">
          <!-- Cards gerados por JS -->
        </div>
      </section>

      <aside class="cart-panel" id="cartPanel">
        <div class="cart-head">
          <div style="font-weight:800">Seu Carrinho</div>
          <div id="clearCartBtn" style="font-size:13px;color:#999;cursor:pointer">Limpar</div>
        </div>
        <div class="cart-items" id="cartItems">
          <div class="empty">Nenhum item no carrinho</div>
        </div>
        <div class="total">
          <div>Total</div>
          <div id="totalAmount">R$ 0,00</div>
        </div>
        <div class="checkout">
          <button id="checkoutBtn" style="width:100%;padding:12px;border-radius:10px;background:var(--red);color:var(--white);font-weight:800;margin-top:12px">Finalizar Compra</button>
        </div>
      </aside>
    </main>

    <button class="fab" id="fabCart">🛒<span id="fabCount" style="margin-left:6px;font-size:13px">0</span></button>

    <footer>Desenvolvido rapidamente — Só App Tudo Baratinho</footer>
  </div>

  <script>
    // Exemplo de dados de produtos (pode substituir por API)
    const PRODUCTS = [
      {id:1,name:'Camiseta básica',price:29.90,thumb:'https://via.placeholder.com/300x300?text=Camiseta'},
      {id:2,name:'Caneca personalizada',price:19.90,thumb:'https://via.placeholder.com/300x300?text=Caneca'},
      {id:3,name:'Fone simples',price:49.90,thumb:'https://via.placeholder.com/300x300?text=Fone'},
      {id:4,name:'Relógio barato',price:79.90,thumb:'https://via.placeholder.com/300x300?text=Relogio'},
      {id:5,name:'Boné snapback',price:34.90,thumb:'https://via.placeholder.com/300x300?text=Bone'},
      {id:6,name:'Capa de celular',price:24.90,thumb:'https://via.placeholder.com/300x300?text=Capa'}
    ];

    // Utilidades
    const $ = sel => document.querySelector(sel);
    const money = v => 'R$ ' + v.toFixed(2).replace('.',',');

    // Estado do carrinho
    let cart = JSON.parse(localStorage.getItem('sodotudo_cart') || '{}');

    function saveCart(){
      localStorage.setItem('sodotudo_cart', JSON.stringify(cart));
      renderCart();
    }

    function addToCart(id){
      cart[id] = (cart[id] || 0) + 1;
      saveCart();
    }
    function removeFromCart(id){
      delete cart[id];
      saveCart();
    }
    function changeQty(id, qty){
      if(qty<=0) removeFromCart(id);
      else { cart[id]=qty; saveCart(); }
    }

    function renderProducts(list){
      const el = $('#products'); el.innerHTML='';
      list.forEach(p=>{
        const div = document.createElement('div'); div.className='card';
        div.innerHTML = `
          <div class="thumb"><img src="${p.thumb}" alt="${p.name}" style="max-width:100%;max-height:100%;border-radius:6px"/></div>
          <div class="meta">
            <div class="name">${p.name}</div>
            <div class="price">${money(p.price)}</div>
            <div class="actions">
              <button class="btn-add" data-id="${p.id}">Adicionar</button>
              <button class="btn-info">Ver</button>
            </div>
          </div>
        `;
        el.appendChild(div);
      });

      // ligar eventos
      document.querySelectorAll('.btn-add').forEach(b=>b.addEventListener('click', e=>{
        const id = e.currentTarget.dataset.id; addToCart(id);
      }));
    }

    function renderCart(){
      const itemsEl = $('#cartItems');
      itemsEl.innerHTML='';
      const ids = Object.keys(cart);
      if(ids.length===0){ itemsEl.innerHTML='<div class="empty">Nenhum item no carrinho</div>'; }
      else {
        let total = 0;
        ids.forEach(id=>{
          const p = PRODUCTS.find(x=>x.id==id);
          const qty = cart[id];
          const row = document.createElement('div'); row.className='cart-row';
          const subtotal = p.price * qty; total += subtotal;
          row.innerHTML = `
            <img src="${p.thumb}" alt="${p.name}"/>
            <div style="flex:1">
              <div style="font-weight:700">${p.name}</div>
              <div style="font-size:13px;color:#666">${money(p.price)} x ${qty} = ${money(subtotal)}</div>
            </div>
            <div class="qty">
              <button data-id="${id}" class="btn-dec">-</button>
              <div style="min-width:22px;text-align:center">${qty}</div>
              <button data-id="${id}" class="btn-inc">+</button>
              <button data-id="${id}" class="btn-rem" style="margin-left:8px;background:transparent;color:#999;border:0">✖</button>
            </div>
          `;
          itemsEl.appendChild(row);
        });
        $('#totalAmount').textContent = money(total);
      }
      // atualizar contadores
      const count = Object.values(cart).reduce((s,n)=>s+n,0);
      $('#cartCount').textContent = 'Carrinho: ' + count;
      $('#fabCount').textContent = count;

      // ligar botões de qty
      document.querySelectorAll('.btn-inc').forEach(b=>b.addEventListener('click',e=>{
        const id = e.currentTarget.dataset.id; changeQty(id, (cart[id]||0)+1);
      }));
      document.querySelectorAll('.btn-dec').forEach(b=>b.addEventListener('click',e=>{
        const id = e.currentTarget.dataset.id; changeQty(id, (cart[id]||0)-1);
      }));
      document.querySelectorAll('.btn-rem').forEach(b=>b.addEventListener('click',e=>{
        const id = e.currentTarget.dataset.id; removeFromCart(id);
      }));

      // quando vazio, total volta a R$0
      if(Object.keys(cart).length===0) $('#totalAmount').textContent = money(0);
    }

    // Search
    $('#search').addEventListener('input', e=>{
      const q = e.target.value.toLowerCase().trim();
      const filtered = PRODUCTS.filter(p=>p.name.toLowerCase().includes(q));
      renderProducts(filtered);
    });

    // Botões do header / mobile
    $('#openCart').addEventListener('click', ()=>{
      document.getElementById('cartPanel').scrollIntoView({behavior:'smooth'});
    });
    $('#fabCart').addEventListener('click', ()=>{
      document.getElementById('cartPanel').scrollIntoView({behavior:'smooth'});
    });

    // Limpar carrinho
    $('#clearCartBtn').addEventListener('click', ()=>{
      if(confirm('Deseja limpar o carrinho?')){ cart={}; saveCart(); }
    });

    // Checkout (mock)
    $('#checkoutBtn').addEventListener('click', ()=>{
      if(Object.keys(cart).length===0){ alert('Seu carrinho está vazio.'); return; }
      // Simular coleta de dados simples
      const name = prompt('Nome para o pedido:');
      if(!name) return alert('Nome obrigatório para seguir.');
      const phone = prompt('Telefone/WhatsApp para contato:');
      if(!phone) return alert('Telefone obrigatório.');

      // Montar resumo do pedido
      let total = 0; let lines = [];
      Object.keys(cart).forEach(id=>{
        const p = PRODUCTS.find(x=>x.id==id);
        const qty = cart[id];
        total += p.price*qty;
        lines.push(`${p.name} x ${qty} = ${money(p.price*qty)}`);
      });

      const summary = `Pedido para: ${name}\nContato: ${phone}\n\nItens:\n${lines.join('\n')}\n\nTotal: ${money(total)}\n\nConfirma envio do pedido?`;
      if(confirm(summary)){
        // Aqui você integraria com API/WhatsApp/Pagamento
        alert('Pedido enviado! Em breve entraremos em contato.');
        // limpar carrinho
        cart={}; saveCart();
      }
    });

    // Inicialização
    renderProducts(PRODUCTS);
    renderCart();
  </script>
</body>
</html>

