# BookMyShow Database Design Assignment

## P1: Entities, Attributes, Table Structures, and Sample Data

### Entities & Attributes

1. **Theatre**
    - `theatre_id` (PK)
    - `name`
    - `location`

2. **Movie**
    - `movie_id` (PK)
    - `title`
    - `language`
    - `format` (e.g., 2D, 3D)
    - `certification`

3. **Show**
    - `show_id` (PK)
    - `theatre_id` (FK)
    - `movie_id` (FK)
    - `show_date`
    - `show_time`

---

### Table Structures & SQL

#### 1. Theatre Table

```sql
CREATE TABLE Theatre (
    theatre_id INT PRIMARY KEY AUTO_INCREMENT,
    name VARCHAR(100) NOT NULL,
    location VARCHAR(100) NOT NULL
);

-- Sample Data
INSERT INTO Theatre (name, location) VALUES
('PVR Nexus', 'Koramangala, Bangalore'),
('INOX Forum', 'Whitefield, Bangalore');
```

#### 2. Movie Table

```sql
CREATE TABLE Movie (
    movie_id INT PRIMARY KEY AUTO_INCREMENT,
    title VARCHAR(100) NOT NULL,
    language VARCHAR(50) NOT NULL,
    format VARCHAR(10) NOT NULL,
    certification VARCHAR(10)
);

-- Sample Data
INSERT INTO Movie (title, language, format, certification) VALUES
('Dasara', 'Telugu', '2D', 'UA'),
('Kisi Ka Bhai Kisi Ki Jaan', 'Hindi', '2D', 'UA'),
('Tu Jhoothi Main Makkaar', 'Hindi', '2D', 'UA'),
('Avatar: The Way of Water', 'English', '3D', 'UA');
```

#### 3. Show Table

```sql
CREATE TABLE Show (
    show_id INT PRIMARY KEY AUTO_INCREMENT,
    theatre_id INT NOT NULL,
    movie_id INT NOT NULL,
    show_date DATE NOT NULL,
    show_time TIME NOT NULL,
    FOREIGN KEY (theatre_id) REFERENCES Theatre(theatre_id),
    FOREIGN KEY (movie_id) REFERENCES Movie(movie_id)
);

-- Sample Data
INSERT INTO Show (theatre_id, movie_id, show_date, show_time) VALUES
(1, 1, '2026-04-25', '12:15:00'),
(1, 2, '2026-04-25', '13:00:00'),
(1, 2, '2026-04-25', '16:10:00'),
(1, 2, '2026-04-25', '20:20:00'),
(1, 2, '2026-04-25', '19:20:00'),
(1, 2, '2026-04-25', '22:30:00'),
(1, 3, '2026-04-25', '15:15:00'),
(1, 4, '2026-04-25', '17:20:00');
```

---

### Normalization
- **1NF**: All tables have atomic values.
- **2NF**: All non-key attributes are fully functionally dependent on the primary key.
- **3NF**: No transitive dependencies.
- **BCNF**: Every determinant is a candidate key.

---

## P2: Query to List All Shows on a Given Date at a Given Theatre

```sql
SELECT 
    m.title AS movie_title,
    m.language,
    m.format,
    s.show_time
FROM 
    Show s
JOIN 
    Movie m ON s.movie_id = m.movie_id
JOIN 
    Theatre t ON s.theatre_id = t.theatre_id
WHERE 
    t.name = 'PVR Nexus'
    AND s.show_date = '2026-04-25'
ORDER BY 
    s.show_time;
```

---

## Sample Output

| movie_title                  | language | format | show_time |
|------------------------------|----------|--------|-----------|
| Dasara                       | Telugu   | 2D     | 12:15:00  |
| Kisi Ka Bhai Kisi Ki Jaan    | Hindi    | 2D     | 13:00:00  |
| Tu Jhoothi Main Makkaar      | Hindi    | 2D     | 15:15:00  |
| Kisi Ka Bhai Kisi Ki Jaan    | Hindi    | 2D     | 16:10:00  |
| Avatar: The Way of Water     | English  | 3D     | 17:20:00  |
| Kisi Ka Bhai Kisi Ki Jaan    | Hindi    | 2D     | 19:20:00  |
| Kisi Ka Bhai Kisi Ki Jaan    | Hindi    | 2D     | 20:20:00  |
| Kisi Ka Bhai Kisi Ki Jaan    | Hindi    | 2D     | 22:30:00  |

---
