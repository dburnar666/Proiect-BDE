-- ==========================================
-- 1. CREAREA TABELELOR (DDL)
-- ==========================================

-- Creare tabelă SUPERVIZOR_ZONA
CREATE TABLE supervizor_zona (
    id_staff NUMBER(4),
    nume_complet VARCHAR2(60) NOT NULL,
    oras_operare VARCHAR2(30) NOT NULL,
    id_coordonator NUMBER(4),
    CONSTRAINT pk_supervizor PRIMARY KEY (id_staff),
    CONSTRAINT fk_supervizor_coord FOREIGN KEY (id_coordonator) REFERENCES supervizor_zona(id_staff)
);

-- Creare tabelă CAR_SHARING_UTILIZATOR (Supertip)
CREATE TABLE car_sharing_utilizator (
    id_utilizator NUMBER(8),
    nume VARCHAR2(40) NOT NULL,
    prenume VARCHAR2(40) NOT NULL,
    email VARCHAR2(80) NOT NULL,
    telefon VARCHAR2(15) NOT NULL,
    data_creare_cont DATE NOT NULL,
    tip_profil CHAR(2) NOT NULL,
    CONSTRAINT pk_utilizator PRIMARY KEY (id_utilizator)
);

-- Creare tabelă CLIENT_CAR_SHARING (Subtip)
CREATE TABLE client_car_sharing (
    id_utilizator NUMBER(8),
    serie_permis VARCHAR2(20) NOT NULL,
    data_expirare DATE NOT NULL,
    status_cont VARCHAR2(15),
    puncte_eco NUMBER(6),
    CONSTRAINT pk_client PRIMARY KEY (id_utilizator),
    CONSTRAINT fk_client_utilizator FOREIGN KEY (id_utilizator) REFERENCES car_sharing_utilizator(id_utilizator)
);

-- Creare tabelă OPERATOR_TEREN (Subtip)
CREATE TABLE operator_teren (
    id_utilizator NUMBER(8),
    insigna_service VARCHAR2(15) NOT NULL,
    id_staff NUMBER(4) NOT NULL,
    tura_operare VARCHAR2(10),
    CONSTRAINT pk_operator PRIMARY KEY (id_utilizator),
    CONSTRAINT fk_operator_utilizator FOREIGN KEY (id_utilizator) REFERENCES car_sharing_utilizator(id_utilizator),
    CONSTRAINT fk_operator_staff FOREIGN KEY (id_staff) REFERENCES supervizor_zona(id_staff)
);

-- Creare tabelă MODEL_CAR_SHARING
CREATE TABLE model_car_sharing (
    id_model NUMBER(3),
    denumire_comerciala VARCHAR2(30) NOT NULL,
    tarif_per_minut NUMBER(4,2) NOT NULL,
    plafon_maxim_24h NUMBER(6,2) NOT NULL,
    CONSTRAINT pk_model_car PRIMARY KEY (id_model)
);

-- Creare tabelă VEHICUL_ELECTRIC
CREATE TABLE vehicul_electric (
    id_vehicul NUMBER(6),
    nr_inmatriculare VARCHAR2(12) NOT NULL,
    procent_baterie NUMBER(3) NOT NULL,
    autonomie_estimata NUMBER(3) NOT NULL,
    status_operational VARCHAR2(20) NOT NULL,
    id_model NUMBER(3) NOT NULL,
    CONSTRAINT pk_vehicul PRIMARY KEY (id_vehicul),
    CONSTRAINT fk_vehicul_model FOREIGN KEY (id_model) REFERENCES model_car_sharing(id_model)
);

-- Creare tabelă CURSA_CLIENT
CREATE TABLE cursa_client (
    id_cursa NUMBER(9),
    data_ora_start DATE NOT NULL,
    id_utilizator NUMBER(8) NOT NULL,
    id_vehicul NUMBER(6) NOT NULL,
    data_ora_stop DATE,
    minute_taxabile NUMBER(5),
    cost_cursa NUMBER(6,2),
    CONSTRAINT pk_cursa PRIMARY KEY (id_cursa),
    CONSTRAINT fk_cursa_client FOREIGN KEY (id_utilizator) REFERENCES client_car_sharing(id_utilizator),
    CONSTRAINT fk_cursa_vehicul FOREIGN KEY (id_vehicul) REFERENCES vehicul_electric(id_vehicul)
);

-- Creare tabelă TRANZACTIE
CREATE TABLE tranzactie (
    id_tranzactie NUMBER(9),
    suma_totala NUMBER(6,2) NOT NULL,
    metoda_plata VARCHAR2(15),
    id_cursa NUMBER(9),
    id_extern_incarcare NUMBER(9),
    CONSTRAINT pk_tranzactie PRIMARY KEY (id_tranzactie),
    CONSTRAINT fk_tranzactie_cursa FOREIGN KEY (id_cursa) REFERENCES cursa_client(id_cursa)
);

-- ==========================================
-- 2. POPULAREA TABELELOR CU DATE (DML)
-- ==========================================

-- Populare SUPERVIZOR_ZONA
INSERT INTO supervizor_zona VALUES (100, 'Popa Alexandru', 'Bucuresti', NULL);
INSERT INTO supervizor_zona VALUES (101, 'Muresan Vasile', 'Cluj-Napoca', 100);
INSERT INTO supervizor_zona VALUES (102, 'Ionescu Elena', 'Timisoara', 100);

-- Populare CAR_SHARING_UTILIZATOR
INSERT INTO car_sharing_utilizator VALUES (10001, 'Radu', 'Mihai', 'mihai.radu@email.com', '0722111222', TO_DATE('12-01-2025', 'DD-MM-YYYY'), 'CL');
INSERT INTO car_sharing_utilizator VALUES (10002, 'Stan', 'Andreea', 'andreea.stan@email.com', '0733222333', TO_DATE('15-02-2025', 'DD-MM-YYYY'), 'CL');
INSERT INTO car_sharing_utilizator VALUES (10003, 'Vlad', 'Cristian', 'cristi.vlad@email.com', '0744333444', TO_DATE('20-03-2025', 'DD-MM-YYYY'), 'CL');
INSERT INTO car_sharing_utilizator VALUES (10004, 'Gheorghe', 'Alina', 'alina.gh@email.com', '0755444555', TO_DATE('05-04-2025', 'DD-MM-YYYY'), 'CL');
INSERT INTO car_sharing_utilizator VALUES (20001, 'Lazar', 'Tudor', 'tudor.op@company.com', '0766111000', TO_DATE('10-12-2024', 'DD-MM-YYYY'), 'OP');
INSERT INTO car_sharing_utilizator VALUES (20002, 'Dima', 'Sorin', 'sorin.dima@company.com', '0766222000', TO_DATE('11-12-2024', 'DD-MM-YYYY'), 'OP');
INSERT INTO car_sharing_utilizator VALUES (20003, 'Marin', 'Ionut', 'ionut.marin@company.com', '0766333000', TO_DATE('15-12-2024', 'DD-MM-YYYY'), 'OP');

-- Populare CLIENT_CAR_SHARING
INSERT INTO client_car_sharing VALUES (10001, 'B12345678', TO_DATE('12-05-2030', 'DD-MM-YYYY'), 'Activ', 150);
INSERT INTO client_car_sharing VALUES (10002, 'B98765432', TO_DATE('20-11-2028', 'DD-MM-YYYY'), 'Activ', 300);
INSERT INTO client_car_sharing VALUES (10003, 'CJ5556667', TO_DATE('01-02-2026', 'DD-MM-YYYY'), 'Suspendat', 0);
INSERT INTO client_car_sharing VALUES (10004, 'TM1112223', TO_DATE('15-08-2032', 'DD-MM-YYYY'), 'Activ', 50);

-- Populare OPERATOR_TEREN
INSERT INTO operator_teren VALUES (20001, 'SRV-001', 101, 'Zi');
INSERT INTO operator_teren VALUES (20002, 'SRV-002', 101, 'Noapte');
INSERT INTO operator_teren VALUES (20003, 'SRV-003', 102, 'Zi');

-- Populare MODEL_CAR_SHARING
INSERT INTO model_car_sharing VALUES (1, 'Dacia Spring', 0.85, 120.00);
INSERT INTO model_car_sharing VALUES (2, 'Renault Zoe', 1.15, 160.00);
INSERT INTO model_car_sharing VALUES (3, 'BMW i3', 1.45, 200.00);

-- Populare VEHICUL_ELECTRIC
INSERT INTO vehicul_electric VALUES (5001, 'CJ 10 EVX', 85, 180, 'Disponibila', 1);
INSERT INTO vehicul_electric VALUES (5002, 'CJ 11 EVX', 20, 45, 'La Incarcat', 1);
INSERT INTO vehicul_electric VALUES (5003, 'B 99 ZOE', 95, 300, 'Disponibila', 2);
INSERT INTO vehicul_electric VALUES (5004, 'TM 01 BMW', 100, 250, 'Disponibila', 3);
INSERT INTO vehicul_electric VALUES (5005, 'B 55 EVY', 15, 30, 'In Service', 1);

-- Populare CURSA_CLIENT
INSERT INTO cursa_client VALUES (900001, TO_DATE('10-05-2026 08:30:00', 'DD-MM-YYYY HH24:MI:SS'), 10001, 5001, TO_DATE('10-05-2026 09:00:00', 'DD-MM-YYYY HH24:MI:SS'), 30, 25.50);
INSERT INTO cursa_client VALUES (900002, TO_DATE('11-05-2026 14:15:00', 'DD-MM-YYYY HH24:MI:SS'), 10002, 5003, TO_DATE('11-05-2026 15:15:00', 'DD-MM-YYYY HH24:MI:SS'), 60, 69.00);
INSERT INTO cursa_client VALUES (900003, TO_DATE('12-05-2026 18:00:00', 'DD-MM-YYYY HH24:MI:SS'), 10004, 5004, TO_DATE('12-05-2026 22:00:00', 'DD-MM-YYYY HH24:MI:SS'), 240, 200.00);
INSERT INTO cursa_client VALUES (900004, TO_DATE('13-05-2026 07:10:00', 'DD-MM-YYYY HH24:MI:SS'), 10001, 5001, NULL, NULL, NULL);

-- Populare TRANZACTIE
INSERT INTO tranzactie VALUES (10000001, 25.50, 'Card', 900001, NULL);
INSERT INTO tranzactie VALUES (10000002, 69.00, 'Apple Pay', 900002, NULL);
INSERT INTO tranzactie VALUES (10000003, 200.00, 'Google Pay', 900003, NULL);
INSERT INTO tranzactie VALUES (10000004, 45.00, 'Card Corporate', NULL, 888888);

-- Salvarea modificarilor (daca platforma o cere)
COMMIT;
