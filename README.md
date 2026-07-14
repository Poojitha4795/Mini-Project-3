# Mini-Project-3

USE redflag;
SELECT DATABASE();

SELECT COUNT(*) AS total_transactions
FROM transactions;

SELECT COUNT(DISTINCT user_id) AS unique_users
FROM transactions;

SELECT MIN(txn_time) AS earliest,
       MAX(txn_time) AS latest
FROM transactions;

SELECT *
FROM transactions
LIMIT 10;

SELECT payment_mode,
COUNT(*)
FROM transactions
GROUP BY payment_mode;

SELECT status,
COUNT(*)
FROM transactions
GROUP BY status;

SELECT txn_type,
COUNT(*)
FROM transactions
GROUP BY txn_type;

SELECT city,
COUNT(*)
FROM transactions
GROUP BY city;

SELECT
MIN(amount),
MAX(amount),
AVG(amount)
FROM transactions;

/*pattern 1 - velocity fraud */
/*detect users making 30 or more transactions in a single day */
SELECT
    user_id,
    DATE(txn_time) AS transaction_date,
    COUNT(txn_id) AS daily_transaction_count
FROM transactions
GROUP BY
    user_id,
    DATE(txn_time)
HAVING COUNT(txn_id) >= 30
ORDER BY daily_transaction_count DESC;
