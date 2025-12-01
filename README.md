from reportlab.platypus import SimpleDocTemplate, Paragraph, Spacer
from reportlab.lib.styles import getSampleStyleSheet
from reportlab.lib.pagesizes import letter

path = "/mnt/data/gerenciamento_bancos.pdf"
styles = getSampleStyleSheet()
story = []

text = """
<h1>Pesquisa sobre Gerenciamento de Banco, Bancos Relacionais e Diagrama de Dados</h1>

<h2>1. Gerenciamento de Banco de Dados</h2>
<p>O gerenciamento de banco de dados refere-se ao conjunto de ferramentas, técnicas e práticas usadas para manipular, organizar, proteger e administrar dados em um sistema. Ele é realizado por meio de um SGBD (Sistema Gerenciador de Banco de Dados), como MySQL, PostgreSQL, SQL Server e Oracle.</p>
<p>Funções principais:</p>
<ul>
<li>Controle de acesso e segurança.</li>
<li>Backup e recuperação de dados.</li>
<li>Gerenciamento de armazenamento.</li>
<li>Otimização de desempenho.</li>
<li>Manutenção e integridade dos dados.</li>
</ul>

<h2>2. Bancos Relacionais</h2>
<p>Os bancos relacionais são um tipo de banco de dados que organiza informações em tabelas formadas por linhas (registros) e colunas (campos). Eles utilizam a linguagem SQL para realizar consultas e operações.</p>
<p>Características:</p>
<ul>
<li>Estrutura tabular organizada.</li>
<li>Relacionamentos entre tabelas por meio de chaves primárias e estrangeiras.</li>
<li>Alta consistência dos dados.</li>
<li>Uso do modelo matemático relacional.</li>
</ul>

<h2>3. Diagrama de Dados (DER)</h2>
<p>O Diagrama Entidade-Relacionamento (DER) é uma representação visual de como os dados se relacionam dentro de um banco. Ele mostra entidades (como tabelas), seus atributos e os relacionamentos entre elas.</p>
<p>Elementos principais:</p>
<ul>
<li><b>Entidades:</b> Representam objetos ou conceitos (ex.: Cliente, Produto).</li>
<li><b>Atributos:</b> Informações pertencentes às entidades (ex.: nome, preço).</li>
<li><b>Relacionamentos:</b> Representam conexões entre entidades (ex.: Cliente faz Pedido).</li>
</ul>

<p>O DER auxilia no planejamento, documentação e criação da estrutura do banco de dados antes de sua implementação.</p>
"""

story.append(Paragraph(text, styles["Normal"]))
story.append(Spacer(1, 12))

doc = SimpleDocTemplate(path, pagesize=letter)
doc.build(story)

path
