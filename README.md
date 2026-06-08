# Graduation-Project 
# Figma links: https://www.figma.com/design/P7xkRabvavCXdnalhn8CpM/anwar.figma?node-id=0-1&p=f&t=Xx8GethXPTUo7EpI-0
# SQL Code:
CREATE DATABASE FoodOrderingSystem;
GO

USE FoodOrderingSystem;
GO

/* =========================
   USERS
========================= */

CREATE TABLE Users (
    UserID INT PRIMARY KEY IDENTITY(1,1),
    FullName NVARCHAR(100) NOT NULL,
    Email NVARCHAR(100) UNIQUE NOT NULL,
    PasswordHash NVARCHAR(255) NOT NULL,

    Role NVARCHAR(50) NOT NULL
    CHECK (Role IN ('Admin','Customer','RestaurantOwner')),

    CreatedAt DATETIME DEFAULT GETDATE()
);

/* =========================
   RESTAURANTS
========================= */

CREATE TABLE Restaurants (
    RestaurantID INT PRIMARY KEY IDENTITY(1,1),

    OwnerID INT NOT NULL,

    RestaurantName NVARCHAR(150) NOT NULL,
    Description NVARCHAR(500),

    PhoneNumber NVARCHAR(20),
    Address NVARCHAR(255),

    LogoURL NVARCHAR(255),

    IsActive BIT DEFAULT 1,

    CreatedAt DATETIME DEFAULT GETDATE(),

    FOREIGN KEY (OwnerID)
    REFERENCES Users(UserID)
);

/* =========================
   CATEGORIES
========================= */

CREATE TABLE Categories (
    CategoryID INT PRIMARY KEY IDENTITY(1,1),

    RestaurantID INT NOT NULL,

    CategoryName NVARCHAR(100) NOT NULL,

    FOREIGN KEY (RestaurantID)
    REFERENCES Restaurants(RestaurantID)
);

/* =========================
   MENU ITEMS
========================= */

CREATE TABLE MenuItems (
    ItemID INT PRIMARY KEY IDENTITY(1,1),

    RestaurantID INT NOT NULL,
    CategoryID INT NOT NULL,

    ItemName NVARCHAR(150) NOT NULL,
    Description NVARCHAR(500),

    Price DECIMAL(10,2) NOT NULL,

    ImageURL NVARCHAR(255),

    IsAvailable BIT DEFAULT 1,

    FOREIGN KEY (RestaurantID)
    REFERENCES Restaurants(RestaurantID),

    FOREIGN KEY (CategoryID)
    REFERENCES Categories(CategoryID)
);

/* =========================
   PACKAGES
========================= */

CREATE TABLE Packages (
    PackageID INT PRIMARY KEY IDENTITY(1,1),

    PackageName NVARCHAR(100) NOT NULL,
    Description NVARCHAR(500),

    DiscountPercentage DECIMAL(5,2),

    Price DECIMAL(10,2),

    DurationDays INT,

    IsActive BIT DEFAULT 1
);

/* =========================
   USER PACKAGES
========================= */

CREATE TABLE UserPackages (
    UserPackageID INT PRIMARY KEY IDENTITY(1,1),

    UserID INT NOT NULL,
    PackageID INT NOT NULL,

    StartDate DATETIME DEFAULT GETDATE(),
    EndDate DATETIME,

    IsActive BIT DEFAULT 1,

    FOREIGN KEY (UserID)
    REFERENCES Users(UserID),

    FOREIGN KEY (PackageID)
    REFERENCES Packages(PackageID)
);

/* =========================
   ORDERS
========================= */

CREATE TABLE Orders (
    OrderID INT PRIMARY KEY IDENTITY(1,1),

    UserID INT NOT NULL,
    RestaurantID INT NOT NULL,

    PackageID INT NULL,

    OrderDate DATETIME DEFAULT GETDATE(),

    Status NVARCHAR(50)
    DEFAULT 'Pending'
    CHECK (
        Status IN (
            'Pending',
            'Preparing',
            'OnTheWay',
            'Delivered',
            'Cancelled'
        )
    ),

    TotalAmount DECIMAL(10,2) DEFAULT 0,

    DiscountAmount DECIMAL(10,2) DEFAULT 0,

    DeliveryFee DECIMAL(10,2) DEFAULT 0,

    DeliveryAddress NVARCHAR(500),

    FOREIGN KEY (UserID)
    REFERENCES Users(UserID),

    FOREIGN KEY (RestaurantID)
    REFERENCES Restaurants(RestaurantID),

    FOREIGN KEY (PackageID)
    REFERENCES Packages(PackageID)
);

/* =========================
   ORDER DETAILS
========================= */

CREATE TABLE OrderDetails (
    OrderDetailID INT PRIMARY KEY IDENTITY(1,1),

    OrderID INT NOT NULL,
    ItemID INT NOT NULL,

    Quantity INT NOT NULL,

    Price DECIMAL(10,2) NOT NULL,

    Notes NVARCHAR(255),

    FOREIGN KEY (OrderID)
    REFERENCES Orders(OrderID),

    FOREIGN KEY (ItemID)
    REFERENCES MenuItems(ItemID)
);

/* =========================
   PAYMENTS
========================= */

CREATE TABLE Payments (
    PaymentID INT PRIMARY KEY IDENTITY(1,1),

    OrderID INT NOT NULL,

    PaymentMethod NVARCHAR(50)
    CHECK (
        PaymentMethod IN (
            'Cash',
            'Card',
            'Wallet'
        )
    ),

    Amount DECIMAL(10,2) NOT NULL,

    PaymentStatus NVARCHAR(50)
    DEFAULT 'Paid'
    CHECK (
        PaymentStatus IN (
            'Paid',
            'Failed',
            'Refunded'
        )
    ),

    TransactionDate DATETIME DEFAULT GETDATE(),

    FOREIGN KEY (OrderID)
    REFERENCES Orders(OrderID)
);

/* =========================
   NOTIFICATIONS
========================= */

CREATE TABLE Notifications (
    NotificationID INT PRIMARY KEY IDENTITY(1,1),

    UserID INT NULL,

    Title NVARCHAR(150),
    Message NVARCHAR(500),

    CreatedAt DATETIME DEFAULT GETDATE(),

    IsRead BIT DEFAULT 0,

    FOREIGN KEY (UserID)
    REFERENCES Users(UserID)
);
INSERT INTO Users (FullName, Email, PasswordHash, Role)
VALUES
('Ahmad Alzoubi', 'ahmad.alzoubi@gmail.com', 'Hash123', 'Admin'),

('Mohammad Khalaf', 'm.khalaf@gmail.com', 'Hash123', 'RestaurantOwner'),
('Omar Haddad', 'omar.haddad@gmail.com', 'Hash123', 'RestaurantOwner'),
('Yousef Nasser', 'y.nasser@gmail.com', 'Hash123', 'RestaurantOwner'),
('Khaled Abu Saleh', 'khaled.abusaleh@gmail.com', 'Hash123', 'RestaurantOwner'),
('Mahmoud Alomari', 'mahmoud.alomari@gmail.com', 'Hash123', 'RestaurantOwner'),
('Alaa Shannaq', 'alaa.shannaq@gmail.com', 'Hash123', 'RestaurantOwner'),
('Anas Qudah', 'anas.qudah@gmail.com', 'Hash123', 'RestaurantOwner'),
('Bashar Samara', 'bashar.samara@gmail.com', 'Hash123', 'RestaurantOwner'),
('Tareq Khreisat', 'tareq.khreisat@gmail.com', 'Hash123', 'RestaurantOwner'),

('Lina Ahmad', 'lina.ahmad@gmail.com', 'Hash123', 'Customer'),
('Rana Ali', 'rana.ali@gmail.com', 'Hash123', 'Customer'),
('Dana Khalil', 'dana.khalil@gmail.com', 'Hash123', 'Customer'),
('Sara Nabil', 'sara.nabil@gmail.com', 'Hash123', 'Customer'),
('Noor Hani', 'noor.hani@gmail.com', 'Hash123', 'Customer'),
('Aya Salem', 'aya.salem@gmail.com', 'Hash123', 'Customer'),
('Mariam Adel', 'mariam.adel@gmail.com', 'Hash123', 'Customer'),
('Reem Samir', 'reem.samir@gmail.com', 'Hash123', 'Customer'),
('Farah Jamal', 'farah.jamal@gmail.com', 'Hash123', 'Customer'),
('Huda Ibrahim', 'huda.ibrahim@gmail.com', 'Hash123', 'Customer'),

('Zaid Mustafa', 'zaid.mustafa@gmail.com', 'Hash123', 'Customer'),
('Laith Hamdan', 'laith.hamdan@gmail.com', 'Hash123', 'Customer'),
('Samer Odeh', 'samer.odeh@gmail.com', 'Hash123', 'Customer'),
('Fadi Darwish', 'fadi.darwish@gmail.com', 'Hash123', 'Customer'),
('Amer Shalabi', 'amer.shalabi@gmail.com', 'Hash123', 'Customer'),
('Rami Yassin', 'rami.yassin@gmail.com', 'Hash123', 'Customer'),
('Nidal Saeed', 'nidal.saeed@gmail.com', 'Hash123', 'Customer'),
('Hassan Qasem', 'hassan.qasem@gmail.com', 'Hash123', 'Customer'),
('Bilal Karaki', 'bilal.karaki@gmail.com', 'Hash123', 'Customer'),
('Wael Zreikat', 'wael.zreikat@gmail.com', 'Hash123', 'Customer');
INSERT INTO Restaurants
(OwnerID, RestaurantName, Description, PhoneNumber, Address, LogoURL)
VALUES

(2, 'McDonalds Amman', 'Fast food restaurant', '0799000001', 'Amman - Sweifieh', 'mcdonalds.png'),
(2, 'Pizza Hut Amman', 'Pizza and Italian meals', '0799000002', 'Amman - Abdoun', 'pizzahut.png'),
(2, 'Hardees Amman', 'Burgers and sandwiches', '0799000003', 'Amman - Khalda', 'hardees.png'),

(3, 'KFC Jordan', 'Fried chicken meals', '0799000004', 'Amman - Gardens', 'kfc.png'),
(3, 'Burger King Amman', 'Flame grilled burgers', '0799000005', 'Amman - Mecca Street', 'burgerking.png'),
(3, 'Popeyes Jordan', 'Louisiana style chicken', '0799000006', 'Amman - Dabouq', 'popeyes.png'),

(4, 'Dominos Pizza', 'Pizza delivery restaurant', '0799000007', 'Amman - Tla Al Ali', 'dominos.png'),
(4, 'Chicago Fried Chicken', 'Chicken and burgers', '0799000008', 'Amman - University Street', 'cfc.png'),
(4, 'FireFly Burger', 'Premium burgers', '0799000009', 'Amman - Abdali', 'firefly.png'),

(5, 'Al Dayaa Restaurant', 'Traditional Jordanian food', '0799000010', 'Amman - Downtown', 'dayaa.png'),
(5, 'Hashem Restaurant', 'Popular falafel and hummus', '0799000011', 'Amman - Downtown', 'hashem.png'),
(5, 'Reem Al Bawadi', 'Arabic grills and dishes', '0799000012', 'Amman - Airport Road', 'reem.png'),

(6, 'Tawaheen Al Hawa', 'Jordanian and Levant cuisine', '0799000013', 'Amman - Jubaiha', 'tawaheen.png'),
(6, 'Jabri Restaurant', 'Arabic food and desserts', '0799000014', 'Amman - Gardens', 'jabri.png'),
(6, 'Ward Restaurant', 'Family dining restaurant', '0799000015', 'Amman - Sweifieh', 'ward.png'),

(7, 'Buffalo Wings & Rings', 'American sports restaurant', '0799000016', 'Amman - Abdoun', 'bwr.png'),
(7, 'Roadster Diner', 'American casual dining', '0799000017', 'Amman - City Mall', 'roadster.png'),
(7, 'Chilis Jordan', 'Tex-Mex cuisine', '0799000018', 'Amman - Mecca Mall', 'chilis.png'),

(8, 'Starbucks Cafe', 'Coffee and beverages', '0799000019', 'Amman - Abdali Mall', 'starbucks.png'),
(8, 'Costa Coffee', 'Coffee shop', '0799000020', 'Amman - Sweifieh', 'costa.png'),
(8, 'Dimitris Coffee', 'Coffee and desserts', '0799000021', 'Amman - Khalda', 'dimitris.png'),

(9, 'Caribou Coffee', 'Coffee and snacks', '0799000022', 'Amman - Taj Mall', 'caribou.png'),
(9, 'Cinnabon Jordan', 'Cinnamon rolls and desserts', '0799000023', 'Amman - City Mall', 'cinnabon.png'),
(9, 'Krispy Kreme Jordan', 'Donuts and coffee', '0799000024', 'Amman - Abdoun', 'krispykreme.png'),

(10, 'Al Aseel Restaurant', 'Arabic grills', '0799000025', 'Amman - Khalda', 'aseel.png'),
(10, 'Rakwet Arab Restaurant', 'Middle Eastern cuisine', '0799000026', 'Amman - Sweifieh', 'rakwetarab.png'),
(10, 'Levant Restaurant', 'Levantine food', '0799000027', 'Amman - Abdoun', 'levant.png'),
(10, 'Fakhr El Din', 'Fine dining Arabic cuisine', '0799000028', 'Amman - 2nd Circle', 'fakhr.png'),
(10, 'Vinaigrette Restaurant', 'International cuisine', '0799000029', 'Amman - Abdoun', 'vinaigrette.png'),
(10, 'Mijana Restaurant', 'Arabic and Jordanian dishes', '0799000030', 'Amman - Airport Road', 'mijana.png');
INSERT INTO Categories (RestaurantID, CategoryName)
VALUES
(1, 'Burgers'),
(2, 'Pizza'),
(3, 'Burgers'),
(4, 'Chicken'),
(5, 'Burgers'),
(6, 'Chicken'),
(7, 'Pizza'),
(8, 'Chicken'),
(9, 'Burgers'),
(10, 'Jordanian Food'),

(11, 'Falafel & Hummus'),
(12, 'Arabic Grills'),
(13, 'Jordanian Food'),
(14, 'Arabic Food'),
(15, 'Family Meals'),
(16, 'American Food'),
(17, 'American Food'),
(18, 'Mexican Food'),
(19, 'Coffee'),
(20, 'Coffee'),

(21, 'Coffee & Desserts'),
(22, 'Coffee'),
(23, 'Desserts'),
(24, 'Donuts'),
(25, 'Arabic Grills'),
(26, 'Middle Eastern Food'),
(27, 'Levant Cuisine'),
(28, 'Fine Dining'),
(29, 'International Food'),
(30, 'Jordanian Cuisine');
INSERT INTO MenuItems
(RestaurantID, CategoryID, ItemName, Description, Price, ImageURL)
VALUES

-- Category 1 (McDonalds - Burgers)
(1,1,'Big Mac','Double beef burger with special sauce',5.50,'bigmac.jpg'),
(1,1,'McChicken','Crispy chicken burger',4.50,'mcchicken.jpg'),
(1,1,'Cheeseburger','Classic cheeseburger',3.50,'cheeseburger.jpg'),

-- Category 2 (Pizza Hut - Pizza)
(2,2,'Pepperoni Pizza','Pepperoni and mozzarella cheese',8.99,'pepperoni.jpg'),
(2,2,'Margherita Pizza','Tomato sauce and cheese',7.99,'margherita.jpg'),
(2,2,'Veggie Pizza','Fresh vegetable toppings',8.49,'veggiepizza.jpg'),

-- Category 3 (Hardees - Burgers)
(3,3,'Famous Star Burger','Charbroiled beef burger',6.25,'famousstar.jpg'),
(3,3,'Super Star Burger','Double beef burger',7.50,'superstar.jpg'),
(3,3,'Chicken Fillet Burger','Chicken breast sandwich',5.75,'chickenfillet.jpg'),

-- Category 4 (KFC - Chicken)
(4,4,'2 Piece Chicken Meal','Chicken with fries and drink',6.99,'kfc2pc.jpg'),
(4,4,'Zinger Sandwich','Spicy chicken sandwich',5.50,'zinger.jpg'),
(4,4,'Twister Wrap','Chicken wrap meal',4.99,'twister.jpg'),

-- Category 5 (Burger King - Burgers)
(5,5,'Whopper','Flame grilled burger',6.50,'whopper.jpg'),
(5,5,'Double Whopper','Double beef burger',7.99,'doublewhopper.jpg'),
(5,5,'Chicken Royale','Chicken sandwich',5.99,'royale.jpg'),

-- Category 6 (Popeyes - Chicken)
(6,6,'Chicken Tenders','Crispy chicken tenders',5.75,'tenders.jpg'),
(6,6,'Spicy Chicken Sandwich','Spicy chicken burger',6.25,'spicychicken.jpg'),
(6,6,'Chicken Box','Chicken meal combo',8.50,'chickenbox.jpg'),

-- Category 7 (Dominos - Pizza)
(7,7,'BBQ Chicken Pizza','BBQ chicken toppings',9.50,'bbqpizza.jpg'),
(7,7,'Extravaganza Pizza','Loaded pizza',10.99,'extravaganza.jpg'),
(7,7,'Cheese Pizza','Classic cheese pizza',7.50,'cheesepizza.jpg'),

-- Category 8 (Chicago Fried Chicken)
(8,8,'Chicken Strips','Fried chicken strips',5.25,'strips.jpg'),
(8,8,'Family Chicken Meal','Family bucket meal',15.99,'familymeal.jpg'),
(8,8,'Chicken Burger','Chicken burger meal',4.99,'cfcburger.jpg'),

-- Category 9 (FireFly Burger)
(9,9,'FireFly Burger','Signature burger',7.99,'fireflyburger.jpg'),
(9,9,'Mushroom Burger','Burger with mushrooms',8.49,'mushroomburger.jpg'),
(9,9,'BBQ Burger','Burger with BBQ sauce',8.25,'bbqburger.jpg'),

-- Category 10 (Al Dayaa)
(10,10,'Mansaf','Traditional Jordanian mansaf',12.99,'mansaf.jpg'),
(10,10,'Maqluba','Chicken maqluba dish',10.99,'maqluba.jpg'),
(10,10,'Musakhan','Traditional musakhan rolls',9.99,'musakhan.jpg');
INSERT INTO Packages
(PackageName, Description, DiscountPercentage, Price, DurationDays, IsActive)
VALUES

('Basic Monthly',
 '5% discount on all orders',
 5.00,
 4.99,
 30,
 1),

('Silver Monthly',
 '10% discount on all orders',
 10.00,
 8.99,
 30,
 1),

('Gold Monthly',
 '15% discount on all orders',
 15.00,
 14.99,
 30,
 1),

('Platinum Monthly',
 '20% discount on all orders',
 20.00,
 19.99,
 30,
 1),

('Basic Yearly',
 '5% discount for one year',
 5.00,
 49.99,
 365,
 1),

('Silver Yearly',
 '10% discount for one year',
 10.00,
 89.99,
 365,
 1),

('Gold Yearly',
 '15% discount for one year',
 15.00,
 149.99,
 365,
 1),

('Platinum Yearly',
 '20% discount for one year',
 20.00,
 199.99,
 365,
 1),

('Student Package',
 'Special package for students',
 12.00,
 6.99,
 30,
 1),

('Family Package',
 'Discounts for family orders',
 18.00,
 24.99,
 30,
 1);
INSERT INTO UserPackages
(UserID, PackageID, StartDate, EndDate, IsActive)
VALUES

(11,1,'2026-01-01','2026-01-31',1),
(12,2,'2026-01-05','2026-02-04',1),
(13,3,'2026-01-10','2026-02-09',1),
(14,4,'2026-01-15','2026-02-14',1),
(15,5,'2026-01-01','2026-12-31',1),

(16,6,'2026-02-01','2027-01-31',1),
(17,7,'2026-02-05','2027-02-04',1),
(18,8,'2026-02-10','2027-02-09',1),
(19,9,'2026-03-01','2026-03-31',1),
(20,10,'2026-03-05','2026-04-04',1),

(21,1,'2026-03-10','2026-04-09',1),
(22,2,'2026-03-15','2026-04-14',1),
(23,3,'2026-04-01','2026-04-30',1),
(24,4,'2026-04-05','2026-05-04',1),
(25,5,'2026-01-01','2026-12-31',1),

(26,6,'2026-05-01','2027-04-30',1),
(27,7,'2026-05-05','2027-05-04',1),
(28,8,'2026-05-10','2027-05-09',1),
(29,9,'2026-06-01','2026-06-30',1),
(30,10,'2026-06-05','2026-07-04',1);
INSERT INTO Orders
(UserID, RestaurantID, PackageID, OrderDate, Status,
 TotalAmount, DiscountAmount, DeliveryFee, DeliveryAddress)
VALUES

(11,1,1,'2026-06-01','Delivered',15.50,0.75,1.50,'Amman - Sweifieh'),
(12,2,2,'2026-06-01','Delivered',22.00,2.20,1.50,'Amman - Abdoun'),
(13,3,3,'2026-06-01','Delivered',18.75,2.81,1.50,'Amman - Khalda'),
(14,4,4,'2026-06-02','Delivered',25.00,5.00,2.00,'Amman - Gardens'),
(15,5,5,'2026-06-02','Delivered',19.50,0.98,1.50,'Amman - Dabouq'),

(16,6,6,'2026-06-02','Delivered',27.25,2.73,2.00,'Amman - Tla Al Ali'),
(17,7,7,'2026-06-03','Delivered',31.00,4.65,2.00,'Amman - University Street'),
(18,8,8,'2026-06-03','Delivered',14.50,2.90,1.50,'Amman - Abdali'),
(19,9,9,'2026-06-03','Delivered',17.75,2.13,1.50,'Amman - Downtown'),
(20,10,10,'2026-06-04','Delivered',35.00,6.30,2.50,'Amman - Airport Road'),

(21,11,1,'2026-06-04','Preparing',12.00,0.60,1.50,'Amman - Jubaiha'),
(22,12,2,'2026-06-04','Preparing',29.50,2.95,2.00,'Amman - Gardens'),
(23,13,3,'2026-06-05','Preparing',21.00,3.15,1.50,'Amman - Sweifieh'),
(24,14,4,'2026-06-05','Preparing',26.25,5.25,2.00,'Amman - Abdoun'),
(25,15,5,'2026-06-05','Preparing',18.00,0.90,1.50,'Amman - Khalda'),

(26,16,6,'2026-06-06','OnTheWay',32.50,3.25,2.00,'Amman - Mecca Street'),
(27,17,7,'2026-06-06','OnTheWay',24.75,3.71,2.00,'Amman - City Mall'),
(28,18,8,'2026-06-06','OnTheWay',28.00,5.60,2.00,'Amman - Mecca Mall'),
(29,19,9,'2026-06-07','OnTheWay',11.50,1.38,1.50,'Amman - Abdali Mall'),
(30,20,10,'2026-06-07','OnTheWay',16.00,2.88,1.50,'Amman - Sweifieh'),

(11,21,1,'2026-06-07','Pending',13.50,0.68,1.50,'Amman - Khalda'),
(12,22,2,'2026-06-07','Pending',22.75,2.28,1.50,'Amman - Taj Mall'),
(13,23,3,'2026-06-08','Pending',9.50,1.43,1.50,'Amman - City Mall'),
(14,24,4,'2026-06-08','Pending',14.25,2.85,1.50,'Amman - Abdoun'),
(15,25,5,'2026-06-08','Pending',33.00,1.65,2.50,'Amman - Khalda'),

(16,26,6,'2026-06-08','Cancelled',20.00,2.00,1.50,'Amman - Sweifieh'),
(17,27,7,'2026-06-08','Cancelled',17.50,2.63,1.50,'Amman - Abdoun'),
(18,28,8,'2026-06-08','Cancelled',42.00,8.40,3.00,'Amman - 2nd Circle'),
(19,29,9,'2026-06-08','Cancelled',24.00,2.88,2.00,'Amman - Abdoun'),
(20,30,10,'2026-06-08','Cancelled',27.50,4.95,2.00,'Amman - Airport Road');
INSERT INTO OrderDetails
(OrderID, ItemID, Quantity, Price, Notes)
VALUES

(1,1,1,5.50,'No onions'),
(1,2,1,4.50,'Extra sauce'),

(2,4,1,8.99,''),
(2,5,1,7.99,'Extra cheese'),

(3,7,1,6.25,''),
(3,9,1,5.75,''),

(4,10,2,6.99,'Spicy'),
(4,11,1,5.50,''),

(5,13,1,6.50,''),
(5,15,1,5.99,''),

(6,16,2,5.75,''),
(6,17,1,6.25,'Extra spicy'),

(7,19,1,9.50,''),
(7,20,1,10.99,''),

(8,22,1,5.25,''),
(8,24,1,4.99,''),

(9,25,1,7.99,''),
(9,26,1,8.49,''),

(10,28,1,12.99,''),
(10,29,1,10.99,''),

(11,30,1,9.99,''),
(11,28,1,12.99,''),

(12,1,2,5.50,''),
(12,3,1,3.50,''),

(13,4,1,8.99,''),
(13,6,1,8.49,''),

(14,7,1,6.25,''),
(14,8,1,7.50,''),

(15,10,1,6.99,''),
(15,12,1,4.99,''),

(16,13,2,6.50,''),
(16,14,1,7.99,''),

(17,16,1,5.75,''),
(17,18,1,8.50,''),

(18,19,1,9.50,''),
(18,21,1,7.50,''),

(19,22,1,5.25,''),
(19,23,1,15.99,'Family meal'),

(20,25,1,7.99,''),
(20,27,1,8.25,''),

(21,28,1,12.99,''),
(21,30,1,9.99,''),

(22,1,1,5.50,''),
(22,2,2,4.50,''),

(23,4,1,8.99,''),
(23,5,1,7.99,''),

(24,7,1,6.25,''),
(24,9,1,5.75,''),

(25,10,1,6.99,''),
(25,11,2,5.50,''),

(26,13,1,6.50,''),
(26,15,1,5.99,''),

(27,16,1,5.75,''),
(27,17,1,6.25,''),

(28,19,2,9.50,''),
(28,20,1,10.99,''),

(29,22,1,5.25,''),
(29,24,1,4.99,''),

(30,25,1,7.99,''),
(30,26,1,8.49,'');
INSERT INTO Payments
(OrderID, PaymentMethod, Amount, PaymentStatus, TransactionDate, TransactionReference)
VALUES

(1,'Cash',6.50,'Paid','2026-06-01','TXN-1001'),
(2,'Card',10.50,'Paid','2026-06-01','TXN-1002'),
(3,'Wallet',8.25,'Paid','2026-06-01','TXN-1003'),
(4,'Card',12.00,'Paid','2026-06-02','TXN-1004'),
(5,'Cash',9.00,'Paid','2026-06-02','TXN-1005'),

(6,'Card',14.50,'Paid','2026-06-02','TXN-1006'),
(7,'Wallet',16.00,'Paid','2026-06-03','TXN-1007'),
(8,'Cash',7.50,'Paid','2026-06-03','TXN-1008'),
(9,'Card',9.75,'Paid','2026-06-03','TXN-1009'),
(10,'Card',18.00,'Paid','2026-06-04','TXN-1010'),

(11,'Cash',6.00,'Paid','2026-06-04','TXN-1011'),
(12,'Card',15.00,'Paid','2026-06-04','TXN-1012'),
(13,'Wallet',11.50,'Paid','2026-06-05','TXN-1013'),
(14,'Card',13.25,'Paid','2026-06-05','TXN-1014'),
(15,'Cash',9.00,'Paid','2026-06-05','TXN-1015'),

(16,'Card',16.25,'Paid','2026-06-06','TXN-1016'),
(17,'Wallet',12.50,'Paid','2026-06-06','TXN-1017'),
(18,'Cash',14.00,'Paid','2026-06-06','TXN-1018'),
(19,'Card',5.75,'Paid','2026-06-07','TXN-1019'),
(20,'Card',8.00,'Paid','2026-06-07','TXN-1020'),

(21,'Cash',6.75,'Paid','2026-06-07','TXN-1021'),
(22,'Card',11.25,'Paid','2026-06-07','TXN-1022'),
(23,'Wallet',5.00,'Paid','2026-06-08','TXN-1023'),
(24,'Card',7.25,'Paid','2026-06-08','TXN-1024'),
(25,'Cash',16.50,'Paid','2026-06-08','TXN-1025'),

(26,'Card',10.00,'Paid','2026-06-08','TXN-1026'),
(27,'Wallet',8.75,'Paid','2026-06-08','TXN-1027'),
(28,'Card',21.00,'Paid','2026-06-08','TXN-1028'),
(29,'Cash',12.00,'Paid','2026-06-08','TXN-1029'),
(30,'Card',13.75,'Paid','2026-06-08','TXN-1030');
INSERT INTO Notifications
(UserID, Title, Message, CreatedAt, IsRead)
VALUES

(11,'Order Confirmed','Your order #1 has been confirmed','2026-06-01',1),
(12,'Order Delivered','Your order #2 has been delivered','2026-06-01',1),
(13,'Order Delivered','Your order #3 has been delivered','2026-06-01',1),
(14,'Order Delivered','Your order #4 has been delivered','2026-06-02',1),
(15,'Order Delivered','Your order #5 has been delivered','2026-06-02',1),

(16,'Order Delivered','Your order #6 has been delivered','2026-06-02',1),
(17,'Order On The Way','Your order #7 is on the way','2026-06-03',1),
(18,'Order Delivered','Your order #8 has been delivered','2026-06-03',1),
(19,'Order Delivered','Your order #9 has been delivered','2026-06-03',1),
(20,'Order Preparing','Your order #10 is being prepared','2026-06-04',1),

(21,'Order Preparing','Your order #11 is being prepared','2026-06-04',0),
(22,'Order Preparing','Your order #12 is being prepared','2026-06-04',0),
(23,'Order Preparing','Your order #13 is being prepared','2026-06-05',0),
(24,'Order Preparing','Your order #14 is being prepared','2026-06-05',0),
(25,'Order Preparing','Your order #15 is being prepared','2026-06-05',0),

(26,'Order On The Way','Your order #16 is on the way','2026-06-06',0),
(27,'Order On The Way','Your order #17 is on the way','2026-06-06',0),
(28,'Order On The Way','Your order #18 is on the way','2026-06-06',0),
(29,'Order On The Way','Your order #19 is on the way','2026-06-07',0),
(30,'Order On The Way','Your order #20 is on the way','2026-06-07',0),

(11,'Order Cancelled','Your order #21 has been cancelled','2026-06-07',0),
(12,'Order Cancelled','Your order #22 has been cancelled','2026-06-07',0),
(13,'Order Cancelled','Your order #23 has been cancelled','2026-06-08',0),
(14,'Order Cancelled','Your order #24 has been cancelled','2026-06-08',0),
(15,'Order Cancelled','Your order #25 has been cancelled','2026-06-08',0),

(16,'Order Update','Your order #26 status updated','2026-06-08',0),
(17,'Order Update','Your order #27 status updated','2026-06-08',0),
(18,'Order Update','Your order #28 status updated','2026-06-08',0),
(19,'Order Update','Your order #29 status updated','2026-06-08',0),
(20,'Order Update','Your order #30 status updated','2026-06-08',0);
بثصب
به
