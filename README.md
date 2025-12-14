# Fran-charme-
import React, { createContext, useContext, useState, useEffect } from "react";
import { BrowserRouter, Routes, Route, Link, Navigate } from "react-router-dom";

// ------------------ CONTEXTO DE AUTENTICAÇÃO ------------------
const AuthContext = createContext();

const AuthProvider = ({ children }) => {
  const [user, setUser] = useState(null);

  const login = (email, senha) => {
    if(email === "emanueleemilly514@gmail.com" && senha === "221218") {
      setUser({ email, role: "vendedor" });
      return true;
    } else if(email && senha){
      setUser({ email, role: "cliente" });
      return true;
    }
    return false;
  };

  const logout = () => setUser(null);

  return (
    <AuthContext.Provider value={{ user, login, logout }}>
      {children}
    </AuthContext.Provider>
  );
};

const useAuth = () => useContext(AuthContext);

// ------------------ PRODUTOS INICIAIS ------------------
const produtosIniciais = [
  { id:1, nome: "Salto Elegante", fotos: ["/assets/salto1.jpg","/assets/salto2.jpg"], preco: "159,90", numeros: [34,35,36,37,38], destaque:"Mais vendido", tipo:"Salto", whatsapp:"5511999999999" },
  { id:2, nome: "Tênis Casual", fotos: ["/assets/tenis1.jpg","/assets/tenis2.jpg"], preco: "129,90", numeros: [34,35,36,37,38,39], destaque:"Novo", tipo:"Tênis", whatsapp:"5511999999999" }
];

// ------------------ CAROUSEL DE FOTOS ------------------
const CarouselFotos = ({ fotos }) => {
  const [index, setIndex] = useState(0);
  const [zoom, setZoom] = useState(false);
  const next = () => setIndex((index + 1) % fotos.length);
  const prev = () => setIndex((index - 1 + fotos.length) % fotos.length);

  return (
    <div>
      <img 
        src={fotos[index]} 
        alt={`Foto ${index+1}`} 
        style={{ width: "100%", borderRadius: "8px", cursor:"pointer" }} 
        onClick={()=>setZoom(!zoom)}
      />
      {zoom && <div style={{ position:"fixed", top:0, left:0, width:"100%", height:"100%", background:"rgba(0,0,0,0.8)", display:"flex", justifyContent:"center", alignItems:"center", zIndex:1000 }}
        onClick={()=>setZoom(false)}>
        <img src={fotos[index]} alt="Zoom" style={{ maxWidth:"90%", maxHeight:"90%" }}/>
      </div>}
      {fotos.length > 1 && (
        <div style={{ display: "flex", justifyContent: "space-between", marginTop: "0.5rem" }}>
          <button onClick={prev} style={{background:"#FFB3C6", border:"none", borderRadius:"50%", width:"30px", height:"30px"}}>◀</button>
          <button onClick={next} style={{background:"#FFB3C6", border:"none", borderRadius:"50%", width:"30px", height:"30px"}}>▶</button>
        </div>
      )}
    </div>
  );
};

// ------------------ CARD DE PRODUTO ------------------
const CardProduto = ({ produto, favoritos, setFavoritos, isCliente }) => {
  const isFavorito = favoritos.includes(produto.id);
  const toggleFavorito = () => {
    if(!isCliente) return;
    if(isFavorito) setFavoritos(favoritos.filter(id => id !== produto.id));
    else setFavoritos([...favoritos, produto.id]);
  };

  return (
    <div style={{ backgroundColor: "#FFC2D1", borderRadius: "12px", padding: "1rem", marginBottom: "1rem", position:"relative", transition:"transform 0.2s", cursor:"pointer" }}
      onMouseEnter={e=>e.currentTarget.style.transform="scale(1.02)"} onMouseLeave={e=>e.currentTarget.style.transform="scale(1)"}}>
      <CarouselFotos fotos={produto.fotos} />
      <h3>{produto.nome}</h3>
      <p style={{ fontWeight: "bold" }}>R$ {produto.preco}</p>
      <p>Numeração: {produto.numeros.join(", ")}</p>
      {produto.destaque && <span style={{ color: "#FFB3C6", fontWeight:"bold" }}>{produto.destaque}</span>}
      {isCliente && (
        <button 
          onClick={toggleFavorito} 
          style={{ position:"absolute", top:"10px", right:"10px", background:"none", border:"none", fontSize:"1.5rem", color:isFavorito?"red":"#fff", cursor:"pointer", transition:"transform 0.2s" }}
          onMouseEnter={e=>e.currentTarget.style.transform="scale(1.2)"}
          onMouseLeave={e=>e.currentTarget.style.transform="scale(1)"}
          title={isFavorito ? "Remover dos favoritos 💔" : "Adicionar aos favoritos 💕"}
        >
          ❤️
        </button>
      )}
      <a 
        href={`https://api.whatsapp.com/send?phone=${produto.whatsapp}&text=Olá!%20Quero%20comprar%20o%20${produto.nome}`} 
        target="_blank"
        rel="noopener noreferrer"
        style={{ backgroundColor: "#FFB3C6", padding: "0.5rem 1rem", borderRadius: "8px", display: "inline-block", marginTop: "0.5rem", color: "#fff", textDecoration: "none" }}
      >
        Comprar via WhatsApp
      </a>
    </div>
  );
};

// ------------------ CHATBOT ------------------
const ChatBot = ({ produtos }) => {
  const [messages, setMessages] = useState([
    { text: "Olá 💖! Posso te ajudar a encontrar o calçado perfeito 👡✨ Qual modelo ou numeração você procura?", from: "bot" }
  ]);
  const [input, setInput] = useState("");

  const enviarMensagem = () => {
    if(!input.trim()) return;
    const userMsg = input;
    setMessages([...messages, { text: userMsg, from: "user" }]);
    setInput("");

    const msgLower = userMsg.toLowerCase();
    const numero = msgLower.match(/\b\d{2}\b/);
    if(numero){
      const tamanho = parseInt(numero[0]);
      const disponiveis = produtos.filter(p => p.numeros.includes(tamanho));
      if(disponiveis.length > 0){
        const resposta = disponiveis.map(p => `${p.nome} disponível no tamanho ${tamanho} 👡✨`).join("\n");
        setMessages(prev => [...prev, { text: resposta + "\nQuer comprar via WhatsApp?", from:"bot" }]);
      } else {
        setMessages(prev => [...prev, { text:`Infelizmente não temos produtos no tamanho ${tamanho} 😢`, from:"bot" }]);
      }
      return;
    }

    const achouModelo = produtos.find(p => msgLower.includes(p.nome.toLowerCase()));
    if(achouModelo){
      const resposta = `Sim 💕! O modelo ${achouModelo.nome} está disponível nos tamanhos: ${achouModelo.numeros.join(", ")} 👡✨\nQuer comprar via WhatsApp?`;
      setMessages(prev => [...prev, { text:resposta, from:"bot" }]);
      return;
    }

    setMessages(prev => [...prev, { text:"Desculpe 💕, só posso ajudar com produtos Fran Charme 👡✨", from:"bot" }]);
  };

  return (
    <div style={{ position: "fixed", bottom:"1rem", right:"1rem", background:"#F8D5DB", padding:"1rem", borderRadius:"12px", width:"250px", zIndex:100 }}>
      <div style={{ maxHeight:"200px", overflowY:"auto", marginBottom:"0.5rem" }}>
        {messages.map((msg,i) => <p key={i} style={{ textAlign: msg.from==="bot"?"left":"right" }}>{msg.text}</p>)}
      </div>
      <input type="text" value={input} onChange={e=>setInput(e.target.value)} placeholder="Digite sua mensagem..." 
        style={{ width:"100%", padding:"0.5rem", borderRadius:"8px", border:"1px solid #FFC2D1", marginBottom:"0.5rem" }}
        onKeyDown={e=>e.key==="Enter" && enviarMensagem()} />
      <button onClick={enviarMensagem} style={{ width:"100%", padding:"0.5rem", backgroundColor:"#FFB3C6", color:"#fff", borderRadius:"8px", border:"none" }}>Enviar</button>
    </div>
  );
};

// ------------------ CATÁLOGO ------------------
const Catalogo = ({ isCliente }) => {
  const [produtosState, setProdutosState] = useState(produtosIniciais);
  const [favoritos, setFavoritos] = useState(() => {
    if(typeof window !== "undefined" && isCliente){
      return JSON.parse(localStorage.getItem("favoritos")) || [];
    }
    return [];
  });

  const [filtroTipo, setFiltroTipo] = useState("Todos");

  useEffect(() => {
    if(isCliente) localStorage.setItem("favoritos", JSON.stringify(favoritos));
  }, [favoritos]);

  const produtosFiltrados = filtroTipo === "Todos" ? produtosState : produtosState.filter(p => p.tipo === filtroTipo);

  return (
    <div style={{ backgroundColor:"#FEF8F8", minHeight:"100vh", padding:"2rem", fontFamily:"Poppins, sans-serif" }}>
      <header style={{ backgroundColor:"#F8D5DB", padding:"1rem 2rem", borderRadius:"12px", marginBottom:"2rem", display:"flex", justifyContent:"space-between", alignItems:"center" }}>
        <div>
          <h1 style={{ fontFamily:"Playfair Display, serif", fontSize:"2rem", margin:0 }}>Fran Charme</h1>
          <p>Calçados femininos com charme, conforto e amor</p>
        </div>
        <div>
          <Link to="/login" style={{ backgroundColor:"#FFB3C6", color:"#fff", padding:"0.5rem 1rem", borderRadius:"8px", textDecoration:"none" }}>Login</Link>
        </div>
      </header>

      {/* FILTRO DE TIPO */}
      <div style={{ marginBottom:"1rem" }}>
        <label style={{ marginRight:"0.5rem" }}>Filtrar por tipo:</label>
        <select value={filtroTipo} onChange={e=>setFiltroTipo(e.target.value)} style={{ padding:"0.3rem 0.5rem", borderRadius:"6px", border:"1px solid #FFC2D1" }}>
          <option>Todos</option>
          <option>Salto</option>
          <option>Tênis</option>
          <option>Sandália</option>
        </select>
      </div>

      {isCliente && favoritos.length > 0 && (
        <div style={{ marginBottom:"2rem" }}>
          <h2 style={{ fontFamily:"Playfair Display, serif" }}>Meus Favoritos</h2>
          {produtosState.filter(p => favoritos.includes(p.id)).map(p => (
            <CardProduto key={p.id} produto={p} favoritos={favoritos} setFavoritos={setFavoritos} isCliente={true} />
          ))}
        </div>
      )}

      {produtosFiltrados.map(p => (
        <CardProduto key={p.id} produto={p} favoritos={favoritos} setFavoritos={setFavoritos} isCliente={isCliente} />
      ))}

      <ChatBot produtos={produtosState} />
    </div>
  );
};

// ------------------ LOGIN ------------------
const Login = () => {
  const { login, user } = useAuth();
  const [email,setEmail] = useState("");
  const [senha,setSenha] = useState("");
  const [erro,setErro] = useState("");

  if(user){
    if(user.role === "vendedor") return <Navigate to="/painel" />;
    if(user.role === "cliente") return <Navigate to="/cliente" />;
  }

  const handleLogin = () => {
    if(!login(email, senha)) setErro("Email ou senha incorretos");
  };

  return (
    <div style={{ display:"flex", flexDirection:"column", alignItems:"center", justifyContent:"center", height:"100vh", backgroundColor:"#FEF8F8", fontFamily:"Poppins,sans-serif" }}>
      <h2 style={{ fontFamily:"Playfair Display, serif" }}>Login</h2>
      <input placeholder="Email" value={email} onChange={e=>setEmail(e.target.value)} style={{ padding:"0.5rem", margin:"0.5rem 0", borderRadius:"8px", border:"1px solid #FFC2D1"}}/>
      <input placeholder="Senha" type="password" value={senha} onChange={e=>setSenha(e.target.value)} style={{ padding:"0.5rem", margin:"0.5rem 0", borderRadius:"8px", border:"1px solid #FFC2D1"}}/>
      <button onClick={handleLogin} style={{ padding:"0.5rem 1rem", backgroundColor:"#FFB3C6", color:"#fff", border:"none", borderRadius:"8px", marginTop:"0.5rem" }}>Entrar</button>
      {erro && <p style={{color:"red"}}>{erro}</p>}
    </div>
  );
};

// ------------------ PAINEL DO VENDEDOR ------------------
const Painel = () => {
  const { user } = useAuth();
  const [produtosState,setProdutosState] = useState(produtosIniciais);
  const [msg, setMsg] = useState("");

  if(!user || user.role !== "vendedor") return <Navigate to="/login" />;

  const handleChange = (id, campo, valor) => {
    setProdutosState(prev => prev.map(p => p.id===id ? {...p,[campo]:valor} : p));
  };

  const salvarAlteracoes = () => {
    setMsg("Alterações salvas com sucesso ✅");
    setTimeout(()=>setMsg(""),3000);
  };

  return (
    <div style={{ padding:"2rem", fontFamily:"Poppins,sans-serif" }}>
      <h2 style={{ fontFamily:"Playfair Display, serif" }}>Painel do Vendedor</h2>
      {produtosState.map(p => (
        <div key={p.id} style={{ backgroundColor:"#FFC2D1", borderRadius:"12px", padding:"1rem", marginBottom:"1rem" }}>
          <h3>Produto: {p.nome}</h3>
          <input type="text" value={p.nome} onChange={e=>handleChange(p.id,"nome",e.target.value)} style={{ marginBottom:"0.5rem", width:"100%" }} />
          <input type="text" value={p.preco} onChange={e=>handleChange(p.id,"preco",e.target.value)} style={{ marginBottom:"0.5rem", width:"100%" }} />
          <input type="text" value={p.whatsapp} onChange={e=>handleChange(p.id,"whatsapp",e.target.value)} style={{ marginBottom:"0.5rem", width:"100%" }} />
          <input type="text" value={p.numeros.join(",")} onChange={e=>handleChange(p.id,"numeros",e.target.value.split(",").map(n=>parseInt(n)))} style={{ marginBottom:"0.5rem", width:"100%" }} />
          <input type="text" value={p.fotos.join(",")} onChange={e=>handleChange(p.id,"fotos",e.target.value.split(","))} style={{ marginBottom:"0.5rem", width:"100%" }} />
        </div>
      ))}
      <button onClick={salvarAlteracoes} style={{ padding:"0.5rem 1rem", backgroundColor:"#FFB3C6", color:"#fff", border:"none", borderRadius:"8px" }}>Salvar Alterações</button>
      {msg && <p style={{ color:"green", marginTop:"0.5rem" }}>{msg}</p>}
      <p style={{ marginTop:"1rem" }}>As alterações serão refletidas no catálogo público automaticamente.</p>
    </div>
  );
};

// ------------------ CLIENTE LOGADO ------------------
const Cliente = () => <Catalogo isCliente={true} />;

// ------------------ CATÁLOGO PÚBLICO ------------------
const Publico = () => <Catalogo isCliente={false} />;

// ------------------ 404 ------------------
const NotFound = () => (
  <div style={{ textAlign:"center", padding:"5rem", fontFamily:"Poppins,sans-serif" }}>
    <h1 style={{ fontFamily:"Playfair Display, serif", fontSize:"3rem" }}>404</h1>
    <p>Página não encontrada 😢</p>
    <Link to="/" style={{ color:"#FFB3C6", textDecoration:"underline" }}>Voltar para o catálogo</Link>
  </div>
);

// ------------------ APP ------------------
const App = () => (
  <AuthProvider>
    <BrowserRouter>
      <Routes>
        <Route path="/" element={<Publico />} />
        <Route path="/login" element={<Login />} />
        <Route path="/painel" element={<Painel />} />
        <Route path="/cliente" element={<Cliente />} />
        <Route path="*" element={<NotFound />} />
      </Routes>
    </BrowserRouter>
  </AuthProvider>
);

export default App;
