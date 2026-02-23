CREATE TABLE Fridge (
    Item_ID INT PRIMARY KEY AUTO_INCREMENT,
    Product_ID INT,
    Product_Name VARCHAR(255),
    Quantity INT,
    Expiration_Date DATE,
    FOREIGN KEY (Product_ID) REFERENCES Shopping_List(Product_ID)
);
INSERT INTO Fridge (Product_ID, Product_Name, Quantity, Expiration_Date) VALUES 
(1, 'Apple', 5, '2023-12-01'), (2, 'Milk', 1, '2023-11-20'), 
(3, 'Bread', 1, '2023-11-15'), (4, 'Eggs', 10, '2023-11-30'), 
(5, 'Butter', 1, '2023-12-10'), (11, 'Cheese', 2, '2023-11-25'),
(12, 'Yogurt', 3, '2023-11-18'), (13, 'Ham', 1, '2023-11-22'),
(14, 'Juice', 2, '2023-12-05'), (15, 'Carrot', 4, '2023-12-15');
