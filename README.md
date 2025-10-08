# construindo-seu-primeiro-projeto-logico-de-banco-de-dados
dio
-- Criação do esquema
CREATE DATABASE IF NOT EXISTS ecommerce;
USE ecommerce;

-- Tabela Cliente
CREATE TABLE Cliente (
  id_cliente INT AUTO_INCREMENT PRIMARY KEY,
  nome_completo VARCHAR(255) NOT NULL,
  email VARCHAR(255) NOT NULL UNIQUE,
  cpf VARCHAR(14) NOT NULL UNIQUE,
  endereco VARCHAR(255)
);

-- Tabela TelefoneCliente (mapeamento de atributo multivalorado)
CREATE TABLE TelefoneCliente (
  id_telefone_cliente INT AUTO_INCREMENT PRIMARY KEY,
  id_cliente INT,
  numero VARCHAR(20) NOT NULL,
  CONSTRAINT fk_telefone_cliente FOREIGN KEY (id_cliente) REFERENCES Cliente(id_cliente)
);

-- Tabela Fornecedor
CREATE TABLE Fornecedor (
  id_fornecedor INT AUTO_INCREMENT PRIMARY KEY,
  razao_social VARCHAR(255) NOT NULL,
  cnpj VARCHAR(18) NOT NULL UNIQUE,
  endereco VARCHAR(255),
  contato VARCHAR(255)
);

-- Tabela Produto
CREATE TABLE Produto (
  id_produto INT AUTO_INCREMENT PRIMARY KEY,
  nome VARCHAR(255) NOT NULL,
  descricao TEXT,
  valor DECIMAL(10, 2) NOT NULL,
  id_fornecedor INT,
  CONSTRAINT fk_fornecedor FOREIGN KEY (id_fornecedor) REFERENCES Fornecedor(id_fornecedor)
);

-- Tabela Pedido
CREATE TABLE Pedido (
  id_pedido INT AUTO_INCREMENT PRIMARY KEY,
  id_cliente INT,
  status ENUM('Em processamento', 'Enviado', 'Entregue', 'Cancelado') DEFAULT 'Em processamento',
  data_pedido DATETIME DEFAULT NOW(),
  valor_total DECIMAL(10, 2),
  CONSTRAINT fk_cliente_pedido FOREIGN KEY (id_cliente) REFERENCES Cliente(id_cliente)
);

-- Tabela ItemPedido (relacionamento N:M entre Pedido e Produto)
CREATE TABLE ItemPedido (
  id_pedido INT,
  id_produto INT,
  quantidade INT NOT NULL,
  preco_item DECIMAL(10, 2) NOT NULL,
  PRIMARY KEY (id_pedido, id_produto),
  CONSTRAINT fk_pedido_item FOREIGN KEY (id_pedido) REFERENCES Pedido(id_pedido),
  CONSTRAINT fk_produto_item FOREIGN KEY (id_produto) REFERENCES Produto(id_produto)
);

-- Tabela Categoria
CREATE TABLE Categoria (
  id_categoria INT AUTO_INCREMENT PRIMARY KEY,
  nome_categoria VARCHAR(255) NOT NULL UNIQUE
);

-- Tabela ProdutoCategoria (relacionamento N:M entre Produto e Categoria)
CREATE TABLE ProdutoCategoria (
  id_produto INT,
  id_categoria INT,
  PRIMARY KEY (id_produto, id_categoria),
  CONSTRAINT fk_produto_cat FOREIGN KEY (id_produto) REFERENCES Produto(id_produto),
  CONSTRAINT fk_categoria_prod FOREIGN KEY (id_categoria) REFERENCES Categoria(id_categoria)
);

-- Tabela Estoque
CREATE TABLE Estoque (
  id_estoque INT AUTO_INCREMENT PRIMARY KEY,
  local VARCHAR(255)
);

-- Tabela ProdutoEstoque (relacionamento N:M entre Produto e Estoque)
CREATE TABLE ProdutoEstoque (
  id_produto INT,
  id_estoque INT,
  quantidade INT NOT NULL,
  PRIMARY KEY (id_produto, id_estoque),
  CONSTRAINT fk_produto_est FOREIGN KEY (id_produto) REFERENCES Produto(id_produto),                                                                                                                           -- Inserir dados de teste
INSERT INTO Cliente (nome_completo, email, cpf, endereco) VALUES
('João da Silva', 'joao.silva@email.com', '111.111.111-11', 'Rua A, 123'),
('Maria Oliveira', 'maria.oliveira@email.com', '222.222.222-22', 'Avenida B, 456'),
('Pedro Souza', 'pedro.souza@email.com', '333.333.333-33', 'Rua C, 789');

INSERT INTO TelefoneCliente (id_cliente, numero) VALUES
(1, '11987654321'),
(1, '11234567890'),
(2, '21998877665');

INSERT INTO Fornecedor (razao_social, cnpj, endereco, contato) VALUES
('Tech Supplies Ltda', '12.345.678/0001-90', 'Rua X, 100', 'contato@tech.com'),
('Eletro Casa S/A', '90.123.456/0001-50', 'Avenida Y, 200', 'vendas@eletro.com');

INSERT INTO Produto (nome, descricao, valor, id_fornecedor) VALUES
('Smartphone XYZ', 'Celular com 128GB e câmera de 48MP', 1500.00, 1),
('Geladeira Frost Free', 'Geladeira branca de 450L', 2500.00, 2),
('Notebook Gamer', 'Notebook com processador i7 e placa RTX 3060', 7000.00, 1);

INSERT INTO Pedido (id_cliente, valor_total, status) VALUES
(1, 1500.00, 'Entregue'),
(2, 2500.00, 'Em processamento'),
(1, 7000.00, 'Enviado');

INSERT INTO ItemPedido (id_pedido, id_produto, quantidade, preco_item) VALUES
(1, 1, 1, 1500.00),
(2, 2, 1, 2500.00),
(3, 3, 1, 7000.00);

INSERT INTO Categoria (nome_categoria) VALUES
('Eletrônicos'),
('Eletrodomésticos'),
('Informática');

INSERT INTO ProdutoCategoria (id_produto, id_categoria) VALUES
(1, 1),
(1, 3),
(2, 2),
(3, 1),
(3, 3);

INSERT INTO Estoque (local) VALUES
('São Paulo'),
('Rio de Janeiro');

INSERT INTO ProdutoEstoque (id_produto, id_estoque, quantidade) VALUES
(1, 1, 50),
(1, 2, 30),
(2, 1, 20),
(3, 1, 15);
SELECT nome, valor FROM Produto;
SELECT nome_completo, email FROM Cliente WHERE endereco = 'Rua A, 123';
SELECT id_pedido, data_pedido, status, SUM(quantidade * preco_item) AS total_calculado
FROM ItemPedido
GROUP BY id_pedido, data_pedido, status;
SELECT nome, valor FROM Produto ORDER BY valor DESC;
SELECT C.nome_categoria, COUNT(PC.id_produto) AS quantidade_produtos
FROM Categoria AS C
JOIN ProdutoCategoria AS PC ON C.id_categoria = PC.id_categoria
GROUP BY C.nome_categoria
HAVING quantidade_produtos > 1;
SELECT
    C.nome_completo AS cliente,
    P.id_pedido AS numero_pedido,
    PR.nome AS produto,
    IP.quantidade,
    IP.preco_item
FROM Cliente AS C
INNER JOIN Pedido AS P ON C.id_cliente = P.id_cliente
INNER JOIN ItemPedido AS IP ON P.id_pedido = IP.id_pedido
INNER JOIN Produto AS PR ON IP.id_produto = PR.id_produto
ORDER BY C.nome_completo, P.data_pedido;

  CONSTRAINT fk_estoque_prod FOREIGN KEY (id_estoque) REFERENCES Estoque(id_estoque)
);
