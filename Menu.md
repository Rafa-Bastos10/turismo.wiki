 HTML:

<div class="menu">
<ol>

    <li><a href="inicio.html" rel="noopener noreferrer" ><h3>INÍCIO</h3></a></li>
    <li><a href="sobre.html" rel="noopener noreferrer"><h3>SOBRE PARATY</h3></a></li>
    <li><a href="hospedagem.html" rel="noopener noreferrer"><h3>HOSPEDAGEM</h3></a></li>
    <li><a href="gastronomia.html" rel="noopener noreferrer"><h3>GASTRONOMIA</h3></a></li>
     <li><a href="dicas.html" rel="noopener noreferrer"><h3>DICAS</h3></a></li>
    <li><a href="contato.html" rel="noopener noreferrer" ><h3>CONTATO</h3></a></li>

</ol>
</div>


CSS:
PODEM MODIFICAR COM A NOVA ESTRUTURA SEMANTICA SE QUISEREM
 
.menu{
    position: absolute;
    top: 7%;
    right: 50%;
    transform: translateX(50%);
}

.menu ol {
    list-style: none;
    margin: 0;
    padding: 0;
    display: flex;
    gap: 25px;
 
}

.menu a {
    color: white;
    text-decoration: none;
}

.menu a:hover {
    background: rgba(255, 198, 41, 0.2);
    color: rgb(115, 141, 255);
    border-bottom: 2px solid rgb(115, 141, 255);
}

.menu h3{
    font-size: 26px;
    margin: 0;
}