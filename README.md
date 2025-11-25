# Project Overview
Library management system that demonstrates advanced PL/SQL programming concepts including collections, records, and GOTO statements for efficient book inventory management, member operations, and fine processing.



# Library-Management-system
 #   Members table
CREATE TABLE members (
    member_id NUMBER PRIMARY KEY,
    member_name VARCHAR2(100),
    email VARCHAR2(150),
    phone VARCHAR2(20),
    membership_type VARCHAR2(50),
    is_active CHAR(1) DEFAULT 'Y'
);

-- Books table  
CREATE TABLE books (
    book_id NUMBER PRIMARY KEY,
    isbn VARCHAR2(20),
    title VARCHAR2(200),
    author VARCHAR2(100),
    publication_year NUMBER,
    total_copies NUMBER
);

-- Book copies table
CREATE TABLE book_copies (
    copy_id NUMBER PRIMARY KEY,
    book_id NUMBER REFERENCES books(book_id),
    copy_number NUMBER,
    status VARCHAR2(20) DEFAULT 'AVAILABLE'
);

-- Loans table
CREATE TABLE loans (
    loan_id NUMBER PRIMARY KEY,
    member_id NUMBER REFERENCES members(member_id),
    copy_id NUMBER REFERENCES book_copies(copy_id),
    issue_date DATE,
    due_date DATE,
    return_date DATE,
    fine_amount NUMBER DEFAULT 0
);


# 1. Member Management Package
CREATE OR REPLACE PACKAGE member_management AS
    -- Record types
    TYPE member_rec IS RECORD (
        member_id members.member_id%TYPE,
        member_name members.member_name%TYPE,
        email members.email%TYPE,
        address_rec address_type
    );
    
    -- Collection types
    TYPE member_assoc_array IS TABLE OF member_rec INDEX BY PLS_INTEGER;
    TYPE member_id_table IS TABLE OF members.member_id%TYPE;
    
    -- Procedures and functions
    PROCEDURE add_member(p_member_rec IN member_rec);
    FUNCTION find_member(p_member_id NUMBER) RETURN member_rec;
    PROCEDURE validate_member_status(p_member_id NUMBER);
END member_management;

# 2. Book Inventory Package
CREATE OR REPLACE PACKAGE book_inventory AS
    -- Nested table for book copies
    TYPE copy_info IS TABLE OF book_copies%ROWTYPE;
    
    -- Record with nested table
    TYPE book_inventory_rec IS RECORD (
        book_details books%ROWTYPE,
        book_copies copy_info
    );
    
    -- Procedures demonstrating GOTO
    PROCEDURE process_book_return(p_copy_id NUMBER);
    PROCEDURE calculate_fine_with_goto(p_loan_id NUMBER);
END book_inventory;

# 3. Reporting Package
CREATE OR REPLACE PACKAGE library_reports AS
    -- VARRAY for fixed categories
    TYPE category_array IS VARRAY(10) OF VARCHAR2(50);
    
    PROCEDURE generate_overdue_report;
    PROCEDURE inventory_status_report;
    PROCEDURE member_activity_summary;
END library_reports;

# GOTO STATEMENT IMPLEMENTATION EXAMPLES
-- Example 1: Error handling with GOTO
PROCEDURE complex_validation IS
    v_status VARCHAR2(20);
BEGIN
    -- Multiple validations
    IF condition1 THEN
        GOTO error_section;
    END IF;
    
    -- Normal processing
    <<normal_processing>>
    -- Main logic here
    RETURN;
    
    <<error_section>>
    -- Error handling logic
    ROLLBACK;
    RAISE_APPLICATION_ERROR(-20001, 'Validation failed');
END;

-- Example 2: Loop control with GOTO
PROCEDURE nested_loop_processing IS
BEGIN
    FOR i IN 1..10 LOOP
        FOR j IN 1..10 LOOP
            IF some_condition THEN
                GOTO end_outer_loop;
            END IF;
        END LOOP;
    END LOOP;
    
    <<end_outer_loop>>
    -- Continue processing
END;
