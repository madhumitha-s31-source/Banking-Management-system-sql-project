# Banking-Management-system-sql-project
Its a project based on the banking management system that is about analyzing the customer's transactions and managing the customers bank records 


CREATE DATABASE BankingAnalysisDB;
USE BankingAnalysisDB;
create table branches(branchid int primary key,branchname varchar(100),location varchar(50))
create table customers(customerid int primary key,customername varchar(100),email varchar(50),phone varchar(15),city varchar(100),branchid int foreign key (branchid) REFERENCES branches(branchid));
CREATE TABLE Accounts (AccountID INT PRIMARY KEY,CustomerID INT,AccountType VARCHAR(30),OpeningBalance DECIMAL(12,2),FOREIGN KEY (CustomerID)REFERENCES Customers(CustomerID));
CREATE TABLE Transactions (TransactionID INT PRIMARY KEY,AccountID INT,TransactionType VARCHAR(20),Amount DECIMAL(12,2),TransactionDate DATE,Status VARCHAR(20),ReferenceNo VARCHAR(30),FOREIGN KEY (AccountID)REFERENCES Accounts(AccountID));
insert into branches values(1,'main branch','chennai'),(2,'city branch','coimbatore'),(3,'central branch','banglore');
insert into customers values
(101,'priya','priya@gmail.com','6745839024','chennai',1),
(102,'arun','arun@gmail.com','9734092165','erode',2),
(103,'seeta','seeta@gmail.com','6453891082','selam',3),
(104,'dev','dev@gmail.com','9442364580','dindugul',1);
insert into accounts values(1001,101,'savings',15000),
(1002,102,'current',100000),
(1003,103,'savings',17000),
(1004,104,'savings',20000);
INSERT INTO Transactions VALUES
(1, 1001, 'Deposit', 5000, '2026-01-01', 'Success', 'REF001'),
(2, 1001, 'Withdrawal', 2000, '2026-01-02', 'Success', 'REF002'),
(3, 1002, 'Deposit', 10000, '2026-01-03', 'Success', 'REF003'),
(4, 1002, 'Withdrawal', 3000, '2026-01-04', 'Success', 'REF004'),
(5, 1003, 'Deposit', 7000, '2026-01-05', 'Success', 'REF005'),
(6, 1003, 'Withdrawal', 1000, '2026-01-06', 'Success', 'REF006'),
(7, 1004, 'Deposit', 4000, '2026-01-07', 'Success', 'REF007');
select * from customers;
select * from transactions where status = 'success';
select * from accounts where accounttype = 'current';
SELECT SUM(Amount) AS TotalDeposits
FROM Transactions
WHERE TransactionType = 'Deposit'
AND Status = 'Success';
select SUM(Amount) AS TotalWithdrawal FROM Transactions where transactiontype = 'Withdrawal' and status = 'success';
SELECT
    A.AccountID,
    C.CustomerName,
    A.OpeningBalance,
    A.OpeningBalance +
    SUM(
        CASE
            WHEN T.TransactionType = 'Deposit'
                THEN T.Amount
            WHEN T.TransactionType = 'Withdrawal'
                THEN -T.Amount
            ELSE 0
        END
    ) AS CurrentBalance
FROM Accounts A
JOIN Customers C
    ON A.CustomerID = C.CustomerID
LEFT JOIN Transactions T
    ON A.AccountID = T.AccountID
    AND T.Status = 'Success'
GROUP BY
    A.AccountID,
    C.CustomerName,
    A.OpeningBalance;
SELECT
    C.CustomerName,
    SUM(T.Amount) AS TotalTransactionAmount
FROM Customers C
JOIN Accounts A
    ON C.CustomerID = A.CustomerID
JOIN Transactions T
    ON A.AccountID = T.AccountID
WHERE T.Status = 'Success'
GROUP BY C.CustomerName
ORDER BY TotalTransactionAmount DESC;

select * from transactions where status = 'failed';
SELECT ReferenceNo,COUNT(*) AS DuplicateCount FROM Transactions GROUP BY ReferenceNo HAVING COUNT(*) > 1;
SELECT
    MONTH(TransactionDate) AS MonthNumber,
    COUNT(*) AS TotalTransactions,
    SUM(Amount) AS TotalAmount
FROM Transactions
WHERE Status = 'Success'
GROUP BY MONTH(TransactionDate)
ORDER BY MonthNumber;

SELECT
    B.BranchName,
    COUNT(C.CustomerID) AS TotalCustomers
FROM Branches B
LEFT JOIN Customers C
    ON B.BranchID = C.BranchID
GROUP BY B.BranchName;

WITH AccountSummary AS
(
    SELECT
        A.AccountID,
        C.CustomerName,
        A.OpeningBalance +
        SUM(
            CASE
                WHEN T.TransactionType = 'Deposit'
                    THEN T.Amount
                WHEN T.TransactionType = 'Withdrawal'
                    THEN -T.Amount
                ELSE 0
            END
        ) AS Balance
    FROM Accounts A
    JOIN Customers C
        ON A.CustomerID = C.CustomerID
    LEFT JOIN Transactions T
        ON A.AccountID = T.AccountID
        AND T.Status = 'Success'
    GROUP BY
        A.AccountID,
        C.CustomerName,
        A.OpeningBalance
)
SELECT *
FROM AccountSummary
WHERE Balance > 20000;

SELECT
    C.CustomerName,
    SUM(T.Amount) AS TotalAmount,
    RANK() OVER (
        ORDER BY SUM(T.Amount) DESC
    ) AS CustomerRank
FROM Customers C
JOIN Accounts A
    ON C.CustomerID = A.CustomerID
JOIN Transactions T
    ON A.AccountID = T.AccountID
WHERE T.Status = 'Success'
GROUP BY C.CustomerName;

CREATE VIEW BankingReport AS
SELECT
    C.CustomerName,
    A.AccountID,
    T.TransactionType,
    T.Amount,
    T.TransactionDate,
    T.Status
FROM Customers C
JOIN Accounts A
    ON C.CustomerID = A.CustomerID
JOIN Transactions T
    ON A.AccountID = T.AccountID;




