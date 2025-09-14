<h1 align='center' >Proyecto Final ABP - FullStack I </h1>
<h2 align='center' >⌨️ Script Database</h2>
<br>
A través del siguiente <a href="https://docs.google.com/spreadsheets/d/1oNL-r0iDb8jIPfSGOQrbja9TW-mMzm4Zmx4D1qBXn5c/edit?usp=sharing" target="_blank">enlace</a> se puede acceder a las ceremonias scrum realizadas durante el proyecto. 
Este documento incluye registros de las reuniones de planificación, dailys, revisiones y retrospectivas. 
Nos permite hacer seguimiento del progreso del equipo, detectar mejoras en el proceso y garantizar la transparencia y comunicación entre los miembros y stakeholders.

```
SET NAMES utf8mb4;
SET FOREIGN_KEY_CHECKS = 0;

DROP TABLE IF EXISTS favoritos;
DROP TABLE IF EXISTS receta_related;
DROP TABLE IF EXISTS receta_tips;
DROP TABLE IF EXISTS receta_steps;
DROP TABLE IF EXISTS receta_nutrition;
DROP TABLE IF EXISTS receta_ingredients;
DROP TABLE IF EXISTS receta_tags;
DROP TABLE IF EXISTS tags;
DROP TABLE IF EXISTS recetas;
DROP TABLE IF EXISTS sesiones;
DROP TABLE IF EXISTS unidades;
DROP TABLE IF EXISTS tipos;
DROP TABLE IF EXISTS dificultades;
DROP TABLE IF EXISTS categorias;
DROP TABLE IF EXISTS usuarios;

SET FOREIGN_KEY_CHECKS = 1;

START TRANSACTION;

-- Catálogos / usuarios
CREATE TABLE usuarios (
  id           VARCHAR(64) PRIMARY KEY,    
  nombre       VARCHAR(100) NOT NULL,
  apellido     VARCHAR(100) NOT NULL,
  email        VARCHAR(255) NOT NULL UNIQUE,
  password     VARCHAR(255) NOT NULL,       
  role         ENUM('admin','user') NOT NULL,
  creado_en    TIMESTAMP NOT NULL DEFAULT CURRENT_TIMESTAMP
) ENGINE=InnoDB DEFAULT CHARSET=utf8mb4;

CREATE TABLE sesiones (
  id           BIGINT UNSIGNED PRIMARY KEY AUTO_INCREMENT,
  usuario_id   VARCHAR(64) NOT NULL,
  token        VARCHAR(255) NOT NULL UNIQUE,
  creado_en    TIMESTAMP NOT NULL DEFAULT CURRENT_TIMESTAMP,
  expira_en    TIMESTAMP NULL,
  CONSTRAINT fk_ses_usuario FOREIGN KEY (usuario_id)
    REFERENCES usuarios(id) ON DELETE CASCADE ON UPDATE CASCADE
) ENGINE=InnoDB DEFAULT CHARSET=utf8mb4;

CREATE TABLE categorias (
  id           INT PRIMARY KEY,
  nombre       VARCHAR(100) NOT NULL UNIQUE,
  imagen       VARCHAR(600) NULL
) ENGINE=InnoDB DEFAULT CHARSET=utf8mb4;

CREATE TABLE dificultades (
  id           INT PRIMARY KEY,
  nombre       VARCHAR(50) NOT NULL UNIQUE
) ENGINE=InnoDB DEFAULT CHARSET=utf8mb4;

CREATE TABLE tipos (
  id           INT PRIMARY KEY,
  nombre       VARCHAR(100) NOT NULL UNIQUE
) ENGINE=InnoDB DEFAULT CHARSET=utf8mb4;


-- Recetas y derivados
CREATE TABLE recetas (
  id                INT PRIMARY KEY,
  autor_id          VARCHAR(64) NOT NULL,
  nombre            VARCHAR(255) NOT NULL,
  descripcion       TEXT,
  porciones         INT,
  tiempo_prep       INT DEFAULT 0,
  tiempo_coc        INT DEFAULT 0,
  categoria_id      INT NULL,    
  dificultad_id     INT NULL,
  tipo_id           INT NULL,
  publicada         BOOLEAN NOT NULL DEFAULT FALSE,
  image_url         VARCHAR(600),
  enlace            VARCHAR(255),
  creado_en         TIMESTAMP NOT NULL DEFAULT CURRENT_TIMESTAMP,
  CONSTRAINT fk_rec_autor       FOREIGN KEY (autor_id)     REFERENCES usuarios(id)     ON DELETE RESTRICT ON UPDATE CASCADE,
  CONSTRAINT fk_rec_categoria   FOREIGN KEY (categoria_id) REFERENCES categorias(id)   ON DELETE SET NULL ON UPDATE CASCADE,
  CONSTRAINT fk_rec_dificultad  FOREIGN KEY (dificultad_id)REFERENCES dificultades(id) ON DELETE SET NULL ON UPDATE CASCADE,
  CONSTRAINT fk_rec_tipo        FOREIGN KEY (tipo_id)      REFERENCES tipos(id)        ON DELETE SET NULL ON UPDATE CASCADE
) ENGINE=InnoDB DEFAULT CHARSET=utf8mb4;

CREATE TABLE tags (
  id        BIGINT UNSIGNED PRIMARY KEY AUTO_INCREMENT,
  nombre    VARCHAR(100) NOT NULL UNIQUE
) ENGINE=InnoDB DEFAULT CHARSET=utf8mb4;

CREATE TABLE receta_tags (
  receta_id INT NOT NULL,
  tag_id    BIGINT UNSIGNED NOT NULL,
  PRIMARY KEY (receta_id, tag_id),
  CONSTRAINT fk_rt_receta FOREIGN KEY (receta_id) REFERENCES recetas(id) ON DELETE CASCADE ON UPDATE CASCADE,
  CONSTRAINT fk_rt_tag    FOREIGN KEY (tag_id)    REFERENCES tags(id)    ON DELETE RESTRICT ON UPDATE CASCADE
) ENGINE=InnoDB DEFAULT CHARSET=utf8mb4;

CREATE TABLE receta_ingredients (
  id         BIGINT UNSIGNED PRIMARY KEY AUTO_INCREMENT,
  receta_id  INT NOT NULL,
  orden      INT NOT NULL,
  texto      VARCHAR(512) NOT NULL,
  CONSTRAINT fk_ri_receta FOREIGN KEY (receta_id) REFERENCES recetas(id) ON DELETE CASCADE ON UPDATE CASCADE,
  INDEX (receta_id, orden)
) ENGINE=InnoDB DEFAULT CHARSET=utf8mb4;

CREATE TABLE receta_nutrition (
  id         BIGINT UNSIGNED PRIMARY KEY AUTO_INCREMENT,
  receta_id  INT NOT NULL,
  label      VARCHAR(100) NOT NULL,
  value_num  DECIMAL(12,2) NULL,
  CONSTRAINT fk_rn_receta FOREIGN KEY (receta_id) REFERENCES recetas(id) ON DELETE CASCADE ON UPDATE CASCADE,
  INDEX (receta_id)
) ENGINE=InnoDB DEFAULT CHARSET=utf8mb4;

CREATE TABLE receta_steps (
  id         BIGINT UNSIGNED PRIMARY KEY AUTO_INCREMENT,
  receta_id  INT NOT NULL,
  orden      INT NOT NULL,
  texto      VARCHAR(512) NOT NULL,
  CONSTRAINT fk_rs_receta FOREIGN KEY (receta_id) REFERENCES recetas(id) ON DELETE CASCADE ON UPDATE CASCADE,
  INDEX (receta_id, orden)
) ENGINE=InnoDB DEFAULT CHARSET=utf8mb4;

CREATE TABLE receta_tips (
  id         BIGINT UNSIGNED PRIMARY KEY AUTO_INCREMENT,
  receta_id  INT NOT NULL,
  orden      INT NOT NULL,
  texto      VARCHAR(512) NOT NULL,
  CONSTRAINT fk_rt2_receta FOREIGN KEY (receta_id) REFERENCES recetas(id) ON DELETE CASCADE ON UPDATE CASCADE,
  INDEX (receta_id, orden)
) ENGINE=InnoDB DEFAULT CHARSET=utf8mb4;

CREATE TABLE receta_related (
  id           BIGINT UNSIGNED PRIMARY KEY AUTO_INCREMENT,
  receta_id    INT NOT NULL,
  titulo       VARCHAR(255) NOT NULL,
  descripcion  VARCHAR(255),
  tiempo       VARCHAR(50),
  dificultad   VARCHAR(50),
  imagen       VARCHAR(512),
  CONSTRAINT fk_rr_receta FOREIGN KEY (receta_id) REFERENCES recetas(id) ON DELETE CASCADE ON UPDATE CASCADE,
  INDEX (receta_id)
) ENGINE=InnoDB DEFAULT CHARSET=utf8mb4;

CREATE TABLE favoritos (
  usuario_id  VARCHAR(64) NOT NULL,
  receta_id   INT NOT NULL,
  creado_en   TIMESTAMP NOT NULL DEFAULT CURRENT_TIMESTAMP,
  PRIMARY KEY (usuario_id, receta_id),
  CONSTRAINT fk_fav_usuario FOREIGN KEY (usuario_id) REFERENCES usuarios(id) ON DELETE CASCADE ON UPDATE CASCADE,
  CONSTRAINT fk_fav_receta  FOREIGN KEY (receta_id)  REFERENCES recetas(id) ON DELETE CASCADE ON UPDATE CASCADE
) ENGINE=InnoDB DEFAULT CHARSET=utf8mb4;


-- SEEDS 

-- usuarios
INSERT INTO usuarios (id, nombre, apellido, email, password, role) VALUES
('1','Admin','Admin','admin@example.com','admin123','admin'),
('2','María','Pérez','maria@example.com','maria123','user'),
('3','Juan','Pérez','juan@example.com','juan123','user'),
('9a5e','Luis','Gutierrez','luis@example.com','luis123','user'),
('e2d5','Pablo','Lorenzo','pablo@example.com','pablo123','user'),
('9ef4','Pato','Filliol','pato@example.com','pato123','user'),
('4688','Juanito','Perez','juanito@example.com','juan123','user');

-- categorias 
INSERT INTO categorias (id, nombre, imagen) VALUES
(1,'Entrada','https://www.recetasnestle.com.mx/sites/default/files/styles/cropped_recipe_card_new/public/srh_recipes/46bdda0dbf686c91ca88af0a14a956c4.jpg.webp?itok=nbb7v7vQ'),
(2,'Plato principal','https://www.recetasnestle.cl/sites/default/files/styles/cropped_recipe_card_new/public/srh_recipes/57d2453074b608263f3a814302cc7864.jpg.webp?itok=ZTNS93BL'),
(3,'Postre','https://encrypted-tbn0.gstatic.com/images?q=tbn:ANd9GcSPYtWBVhF8IyWX1lUJS37W-9uHFxYJuwzT8w&s'),
(4,'Bebida','https://img.freepik.com/foto-gratis/gente-bebiendo-cocteles_23-2150168872.jpg?semt=ais_hybrid&w=740&q=80'),
(5,'Vegetariano','https://www.fithappysisters.com/Portals/FitHappySister/Mercadillo/files/Receta-Vegetariana_-Budha-bowl-Horizontal.jpg');

-- dificultades
INSERT INTO dificultades (id, nombre) VALUES
(1,'facil'),(2,'medio'),(3,'dificil');

-- tipos
INSERT INTO tipos (id, nombre) VALUES
(1,'Carnes'),(2,'Vegetariana'),(3,'Vegana'),
(4,'Mariscos'),(5,'Pastas'),(6,'Pollo'),(7,'Postres');

-- Recetas

-- 1) Ensalada César
INSERT INTO recetas
(id, autor_id, nombre, descripcion, porciones, tiempo_prep, tiempo_coc,
 categoria_id, dificultad_id, tipo_id, publicada, image_url, enlace)
VALUES
(1,'1','Ensalada César',
 'Clásica ensalada con lechuga romana, crutones y aderezo con parmesano.',
 2,10,0,
 (SELECT id FROM categorias   WHERE nombre='Entrada'),
 (SELECT id FROM dificultades WHERE nombre='facil'),
 (SELECT id FROM tipos        WHERE nombre='Vegetariana'),
 TRUE,
 'https://upload.wikimedia.org/wikipedia/commons/thumb/5/53/Ensalada_Cesar.jpg/960px-Ensalada_Cesar.jpg?20070318135147',
 '/detail-recipe/1');

-- tags
INSERT IGNORE INTO tags (nombre) VALUES ('Ensalada'),('Rápida'),('Fresca');
INSERT INTO receta_tags (receta_id, tag_id)
SELECT 1, id FROM tags WHERE nombre IN ('Ensalada','Rápida','Fresca');

-- ingredientes
INSERT INTO receta_ingredients (receta_id, orden, texto) VALUES
(1,1,'200 g lechuga romana'),
(1,2,'30 g queso parmesano'),
(1,3,'60 g crutones'),
(1,4,'5 g ajo'),
(1,5,'60 g mayonesa'),
(1,6,'15 ml jugo de limón'),
(1,7,'15 ml aceite de oliva'),
(1,8,'Sal y pimienta a gusto');

-- nutrition
INSERT INTO receta_nutrition (receta_id, label, value_num) VALUES
(1,'Calorías',320),(1,'Proteínas',10),(1,'Grasas',22),(1,'Carbohidratos',18);

-- steps
INSERT INTO receta_steps (receta_id, orden, texto) VALUES
(1,1,'Preparar aderezo con mayonesa, ajo, limón y aceite.'),
(1,2,'Tostar crutones.'),
(1,3,'Mezclar lechuga, aderezo, crutones y parmesano.');

-- tips
INSERT INTO receta_tips (receta_id, orden, texto) VALUES
(1,1,'Sumá anchoas si querés un sabor más clásico.'),
(1,2,'Serví bien fría.');

-- related
INSERT INTO receta_related (receta_id, titulo, descripcion, tiempo, dificultad, imagen) VALUES
(1,'Ensalada Caprese','Tomate, mozzarella, albahaca.','10 min','facil','/img-recipe-1.webp');


-- 2) Tacos de pollo a la plancha
INSERT INTO recetas
(id, autor_id, nombre, descripcion, porciones, tiempo_prep, tiempo_coc,
 categoria_id, dificultad_id, tipo_id, publicada, image_url, enlace)
VALUES
(2,'2','Tacos de pollo a la plancha',
 'Tortillas con pollo marinado, cebolla y cilantro; servir con lima.',
 4,20,10,
 (SELECT id FROM categorias   WHERE nombre='Plato principal'),
 (SELECT id FROM dificultades WHERE nombre='facil'),
 (SELECT id FROM tipos        WHERE nombre='Pollo'),
 TRUE,
 'https://upload.wikimedia.org/wikipedia/commons/thumb/c/c8/Grilled_chicken_tacos.jpg/960px-Grilled_chicken_tacos.jpg?20131006155121',
 '/detail-recipe/2');

INSERT IGNORE INTO tags (nombre) VALUES ('Mexicana'),('Rápida');
INSERT INTO receta_tags (receta_id, tag_id)
SELECT 2, id FROM tags WHERE nombre IN ('Mexicana','Rápida');

INSERT INTO receta_ingredients (receta_id, orden, texto) VALUES
(2,1,'400 g pechuga de pollo'),
(2,2,'8 u tortillas de maíz'),
(2,3,'80 g cebolla blanca'),
(2,4,'10 g cilantro'),
(2,5,'2 u limas'),
(2,6,'10 ml aceite de oliva'),
(2,7,'Sal a gusto');

INSERT INTO receta_nutrition (receta_id, label, value_num) VALUES
(2,'Calorías',520),(2,'Proteínas',36),(2,'Grasas',18),(2,'Carbohidratos',54);

INSERT INTO receta_steps (receta_id, orden, texto) VALUES
(2,1,'Marinar pollo con sal y aceite.'),
(2,2,'Plancha fuerte 10 min, filetear.'),
(2,3,'Servir en tortillas con cebolla y cilantro; lima a gusto.');

INSERT INTO receta_tips (receta_id, orden, texto) VALUES
(2,1,'Sumá palta y salsa picante.');


-- 3) Sushi maki vegetariano
INSERT INTO recetas
(id, autor_id, nombre, descripcion, porciones, tiempo_prep, tiempo_coc,
 categoria_id, dificultad_id, tipo_id, publicada, image_url, enlace)
VALUES
(3,'3','Sushi maki vegetariano',
 'Rolls con palta y pepino.',
 2,25,0,
 (SELECT id FROM categorias   WHERE nombre='Vegetariano'),
 (SELECT id FROM dificultades WHERE nombre='medio'),
 (SELECT id FROM tipos        WHERE nombre='Vegetariana'),
 TRUE,
 'https://upload.wikimedia.org/wikipedia/commons/thumb/0/02/Vegetarian_Sushi_Maki_roll.jpg/500px-Vegetarian_Sushi_Maki_roll.jpg?20210923230557',
 '/detail-recipe/3');

INSERT IGNORE INTO tags (nombre) VALUES ('Japonés'),('Frío');
INSERT INTO receta_tags (receta_id, tag_id)
SELECT 3, id FROM tags WHERE nombre IN ('Japonés','Frío');

INSERT INTO receta_ingredients (receta_id, orden, texto) VALUES
(3,1,'200 g arroz sushi'),
(3,2,'20 ml vinagre de arroz'),
(3,3,'2 u nori'),
(3,4,'1 u palta'),
(3,5,'1 u pepino'),
(3,6,'Sal a gusto');

INSERT INTO receta_nutrition (receta_id, label, value_num) VALUES
(3,'Calorías',420),(3,'Proteínas',8),(3,'Grasas',10),(3,'Carbohidratos',72);

INSERT INTO receta_steps (receta_id, orden, texto) VALUES
(3,1,'Cocinar y avinagrar arroz.'),
(3,2,'Armar rolls.'),
(3,3,'Cortar y servir.');

INSERT INTO receta_tips (receta_id, orden, texto) VALUES
(3,1,'Usá esterilla para enrollar.');


-- 4) Empanadas de jamón y queso
INSERT INTO recetas
(id, autor_id, nombre, descripcion, porciones, tiempo_prep, tiempo_coc,
 categoria_id, dificultad_id, tipo_id, publicada, image_url, enlace)
VALUES
(4,'1','Empanadas de jamón y queso',
 'Empanadas al horno con jamón y queso.',
 6,25,20,
 (SELECT id FROM categorias   WHERE nombre='Plato principal'),
 (SELECT id FROM dificultades WHERE nombre='facil'),
 (SELECT id FROM tipos        WHERE nombre='Carnes'),
 TRUE,
 'https://upload.wikimedia.org/wikipedia/commons/thumb/0/08/Empanadas_argentinas_de_jam%C3%B3n_y_queso_con_or%C3%A9gano_y_tomate%2C_pinceladas_con_huevo_batido.jpg/960px-Empanadas_argentinas_de_jam%C3%B3n_y_queso_con_or%C3%A9gano_y_tomate%2C_pinceladas_con_huevo_batido.jpg?20250417185335',
 '/detail-recipe/4');

INSERT IGNORE INTO tags (nombre) VALUES ('Horno'),('Criolla');
INSERT INTO receta_tags (receta_id, tag_id)
SELECT 4, id FROM tags WHERE nombre IN ('Horno','Criolla');

INSERT INTO receta_ingredients (receta_id, orden, texto) VALUES
(4,1,'12 u tapas de empanada'),
(4,2,'200 g jamón cocido'),
(4,3,'200 g mozzarella'),
(4,4,'1 u huevo'),
(4,5,'Orégano a gusto');

INSERT INTO receta_nutrition (receta_id, label, value_num) VALUES
(4,'Calorías',780),(4,'Proteínas',38),(4,'Grasas',42),(4,'Carbohidratos',58);

INSERT INTO receta_steps (receta_id, orden, texto) VALUES
(4,1,'Rellenar y cerrar.'),
(4,2,'Pincelar huevo.'),
(4,3,'Hornear 20 min.');

INSERT INTO receta_tips (receta_id, orden, texto) VALUES
(4,1,'Sellá con repulgue firme.');


-- 5) Milanesa napolitana
INSERT INTO recetas
(id, autor_id, nombre, descripcion, porciones, tiempo_prep, tiempo_coc,
 categoria_id, dificultad_id, tipo_id, publicada, image_url, enlace)
VALUES
(5,'2','Milanesa napolitana',
 'Clásico con salsa de tomate, jamón y mozzarella.',
 2,15,20,
 (SELECT id FROM categorias   WHERE nombre='Plato principal'),
 (SELECT id FROM dificultades WHERE nombre='medio'),
 (SELECT id FROM tipos        WHERE nombre='Carnes'),
 TRUE,
 'https://upload.wikimedia.org/wikipedia/commons/thumb/a/a9/Milanesa_napolitana.jpg/960px-Milanesa_napolitana.jpg?20130213142134',
 '/detail-recipe/5');

INSERT IGNORE INTO tags (nombre) VALUES ('Horno'),('Frita');
INSERT INTO receta_tags (receta_id, tag_id)
SELECT 5, id FROM tags WHERE nombre IN ('Horno','Frita');

INSERT INTO receta_ingredients (receta_id, orden, texto) VALUES
(5,1,'300 g nalga para milanesa'),
(5,2,'1 u huevo'),
(5,3,'100 g pan rallado'),
(5,4,'120 ml salsa de tomate'),
(5,5,'80 g jamón cocido'),
(5,6,'120 g mozzarella'),
(5,7,'Sal a gusto');

INSERT INTO receta_nutrition (receta_id, label, value_num) VALUES
(5,'Calorías',920),(5,'Proteínas',55),(5,'Grasas',52),(5,'Carbohidratos',52);

INSERT INTO receta_steps (receta_id, orden, texto) VALUES
(5,1,'Empanar y dorar.'),
(5,2,'Cubrir con salsa, jamón y queso.'),
(5,3,'Gratinar.');

INSERT INTO receta_tips (receta_id, orden, texto) VALUES
(5,1,'Queda genial con papas al horno.');


-- 6) Ñoquis de papa con salsa arrabbiata
INSERT INTO recetas
(id, autor_id, nombre, descripcion, porciones, tiempo_prep, tiempo_coc,
 categoria_id, dificultad_id, tipo_id, publicada, image_url, enlace)
VALUES
(6,'3','Ñoquis de papa con salsa arrabbiata',
 'Ñoquis caseros con salsa picante de tomate y berenjena.',
 3,30,10,
 (SELECT id FROM categorias   WHERE nombre='Plato principal'),
 (SELECT id FROM dificultades WHERE nombre='medio'),
 (SELECT id FROM tipos        WHERE nombre='Pastas'),
 TRUE,
 'https://upload.wikimedia.org/wikipedia/commons/thumb/c/cd/Potato_gnocchi%2C_aubergine_arrabiata.jpg/960px-Potato_gnocchi%2C_aubergine_arrabiata.jpg?20220724035806',
 '/detail-recipe/6');

INSERT IGNORE INTO tags (nombre) VALUES ('Pasta'),('Picante');
INSERT INTO receta_tags (receta_id, tag_id)
SELECT 6, id FROM tags WHERE nombre IN ('Pasta','Picante');

INSERT INTO receta_ingredients (receta_id, orden, texto) VALUES
(6,1,'600 g papa'),
(6,2,'180 g harina 0000'),
(6,3,'250 ml salsa arrabbiata'),
(6,4,'150 g berenjena'),
(6,5,'Sal a gusto');

INSERT INTO receta_nutrition (receta_id, label, value_num) VALUES
(6,'Calorías',640),(6,'Proteínas',14),(6,'Grasas',14),(6,'Carbohidratos',110);

INSERT INTO receta_steps (receta_id, orden, texto) VALUES
(6,1,'Hervir y pisar papa.'),
(6,2,'Formar ñoquis y hervir.'),
(6,3,'Mezclar con salsa y berenjena.');

INSERT INTO receta_tips (receta_id, orden, texto) VALUES
(6,1,'Si se pega, sumá harina de a poco.');


-- 7) Ceviche clásico peruano
INSERT INTO recetas
(id, autor_id, nombre, descripcion, porciones, tiempo_prep, tiempo_coc,
 categoria_id, dificultad_id, tipo_id, publicada, image_url, enlace)
VALUES
(7,'1','Ceviche clásico peruano',
 'Pescado blanco en lima con cebolla morada y cilantro.',
 2,20,0,
 (SELECT id FROM categorias   WHERE nombre='Plato principal'),
 (SELECT id FROM dificultades WHERE nombre='medio'),
 (SELECT id FROM tipos        WHERE nombre='Mariscos'),
 TRUE,
 'https://upload.wikimedia.org/wikipedia/commons/thumb/9/9d/Ceviche_Peruvian_dish.jpg/500px-Ceviche_Peruvian_dish.jpg?20200219195301',
 '/detail-recipe/7');

INSERT IGNORE INTO tags (nombre) VALUES ('Peruano'),('Fresco');
INSERT INTO receta_tags (receta_id, tag_id)
SELECT 7, id FROM tags WHERE nombre IN ('Peruano','Fresco');

INSERT INTO receta_ingredients (receta_id, orden, texto) VALUES
(7,1,'300 g pescado blanco'),
(7,2,'4 u limas'),
(7,3,'120 g cebolla morada'),
(7,4,'10 g cilantro'),
(7,5,'Sal a gusto');

INSERT INTO receta_nutrition (receta_id, label, value_num) VALUES
(7,'Calorías',300),(7,'Proteínas',34),(7,'Grasas',6),(7,'Carbohidratos',16);

INSERT INTO receta_steps (receta_id, orden, texto) VALUES
(7,1,'Cubetear pescado y salar.'),
(7,2,'Agregar lima, cebolla y cilantro.'),
(7,3,'Reposar y servir.');

INSERT INTO receta_tips (receta_id, orden, texto) VALUES
(7,1,'Usá lima fresca, no embotellada.');


-- 8) Asado argentino a la parrilla
INSERT INTO recetas
(id, autor_id, nombre, descripcion, porciones, tiempo_prep, tiempo_coc,
 categoria_id, dificultad_id, tipo_id, publicada, image_url, enlace)
VALUES
(8,'2','Asado argentino a la parrilla',
 'Cortes a las brasas; cocción lenta.',
 4,15,60,
 (SELECT id FROM categorias   WHERE nombre='Plato principal'),
 (SELECT id FROM dificultades WHERE nombre='medio'),
 (SELECT id FROM tipos        WHERE nombre='Carnes'),
 TRUE,
 'https://upload.wikimedia.org/wikipedia/commons/thumb/4/45/Asado_argentino.jpg/960px-Asado_argentino.jpg?20060601193028',
 '/detail-recipe/8');

INSERT IGNORE INTO tags (nombre) VALUES ('Parrilla'),('Clásico');
INSERT INTO receta_tags (receta_id, tag_id)
SELECT 8, id FROM tags WHERE nombre IN ('Parrilla','Clásico');

INSERT INTO receta_ingredients (receta_id, orden, texto) VALUES
(8,1,'1500 g carne de asado'),
(8,2,'4 u chorizos'),
(8,3,'Sal gruesa a gusto');

INSERT INTO receta_nutrition (receta_id, label, value_num) VALUES
(8,'Calorías',1200),(8,'Proteínas',90),(8,'Grasas',84),(8,'Carbohidratos',6);

INSERT INTO receta_steps (receta_id, orden, texto) VALUES
(8,1,'Prender el fuego.'),
(8,2,'Cocinar lento, girando.'),
(8,3,'Reposar y servir.');

INSERT INTO receta_tips (receta_id, orden, texto) VALUES
(8,1,'No pinches la carne para no perder jugos.');


-- 9) Tarta de chocolate con crème anglaise
INSERT INTO recetas
(id, autor_id, nombre, descripcion, porciones, tiempo_prep, tiempo_coc,
 categoria_id, dificultad_id, tipo_id, publicada, image_url, enlace)
VALUES
(9,'3','Tarta de chocolate con crème anglaise',
 'Tarta cremosa de chocolate con salsa inglesa.',
 8,20,30,
 (SELECT id FROM categorias   WHERE nombre='Postre'),
 (SELECT id FROM dificultades WHERE nombre='medio'),
 (SELECT id FROM tipos        WHERE nombre='Postres'),
 TRUE,
 'https://upload.wikimedia.org/wikipedia/commons/thumb/5/52/Chocolate_tart%2C_Paris.jpg/960px-Chocolate_tart%2C_Paris.jpg?20221204154610',
 '/detail-recipe/9');

INSERT IGNORE INTO tags (nombre) VALUES ('Postre'),('Chocolate');
INSERT INTO receta_tags (receta_id, tag_id)
SELECT 9, id FROM tags WHERE nombre IN ('Postre','Chocolate');

INSERT INTO receta_ingredients (receta_id, orden, texto) VALUES
(9,1,'200 g chocolate amargo'),
(9,2,'120 g manteca'),
(9,3,'120 g azúcar'),
(9,4,'180 g harina'),
(9,5,'3 u huevos'),
(9,6,'250 ml leche'),
(9,7,'100 ml crema'),
(9,8,'3 u yemas');

INSERT INTO receta_nutrition (receta_id, label, value_num) VALUES
(9,'Calorías',480),(9,'Proteínas',7),(9,'Grasas',28),(9,'Carbohidratos',50);

INSERT INTO receta_steps (receta_id, orden, texto) VALUES
(9,1,'Derretir chocolate y manteca.'),
(9,2,'Mezclar con huevos, azúcar y harina.'),
(9,3,'Hornear y acompañar con crème anglaise.');

INSERT INTO receta_tips (receta_id, orden, texto) VALUES
(9,1,'Usá cacao en polvo para espolvorear.');

COMMIT;

```