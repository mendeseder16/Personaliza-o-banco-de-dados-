# Personaliza-o-banco-de-dados-

Este desafio de banco de dados é um passo fundamental para transformar um esquema simples em um sistema de **alta performance** e **automatizado**. Índices otimizam a leitura, enquanto Procedures encapsulam a lógica de negócio diretamente no servidor.

Abaixo, apresento uma estrutura sugerida para ambos os cenários (**Company** e **E-commerce**), focando nos casos de uso mais comuns.

---

## 1. Criação de Índices (Otimização de Consultas)

Os índices devem ser criados com base nas colunas que aparecem frequentemente nas cláusulas `WHERE`, `JOIN` e `ORDER BY`.

### Cenário: Company
Aqui, o foco costuma ser na busca por funcionários e departamentos.

* **Índice por Departamento:** Agiliza a listagem de funcionários de um setor específico.
    ```sql
    CREATE INDEX idx_employee_dept ON employee(dno);
    ```
* **Índice por Nome Composto:** Útil para buscas de RH por nome completo.
    ```sql
    CREATE INDEX idx_employee_name ON employee(fname, lname);
    ```

### Cenário: E-commerce
O foco muda para o status de pedidos e rastreio de clientes.

* **Busca de Pedidos por Cliente:** Essencial para a tela "Meus Pedidos".
    ```sql
    CREATE INDEX idx_orders_customer ON orders(idOrderCustomer);
    ```
* **Filtro de Produtos por Categoria:** Otimiza a navegação no site.
    ```sql
    CREATE INDEX idx_product_category ON product(category);
    ```

---

## 2. Criação de Procedures (Automação de Lógica)

As Procedures permitem que você execute sequências complexas de comandos SQL com uma única chamada.

### Cenário: Company – Reajuste Salarial
Uma procedure para aplicar aumento percentual a todos os funcionários de um departamento específico.

```sql
DELIMITER //
CREATE PROCEDURE sp_UpdateSalaryByDept(IN dept_id INT, IN percentage DECIMAL(5,2))
BEGIN
    UPDATE employee 
    SET salary = salary * (1 + percentage / 100)
    WHERE dno = dept_id;
END //
DELIMITER ;
```

### Cenário: E-commerce – Atualização de Status de Pedido
Uma procedure para alterar o status do pedido e registrar a data de atualização.

```sql
DELIMITER //
CREATE PROCEDURE sp_UpdateOrderStatus(IN order_id INT, IN new_status ENUM('Cancelado', 'Confirmado', 'Enviado'))
BEGIN
    UPDATE orders 
    SET orderStatus = new_status 
    WHERE idOrder = order_id;
    
    -- Exemplo de lógica adicional: se enviado, poderíamos disparar um log ou trigger
END //
DELIMITER ;
```

---

## Dicas de Boas Práticas

1.  **Não exagere nos Índices:** Cada índice criado acelera a leitura (`SELECT`), mas torna a escrita (`INSERT`, `UPDATE`) um pouco mais lenta, pois o banco precisa atualizar o índice também.
2.  **Use `EXPLAIN`:** Antes de criar um índice, use o comando `EXPLAIN SELECT ...` para ver se o MySQL (ou seu SGBD) realmente precisa de um índice para aquela consulta.
3.  **Tratamento de Erros:** Em Procedures reais, é recomendável usar `DECLARE EXIT HANDLER FOR SQLEXCEPTION` para realizar um **Rollback** caso algo dê errado no meio da transação.
