Architektura zakłada komunikację między usługami opartą o zapytania REST. 
~Istnieje jednak jeden przypadek w którym komunikacja przebiega w inny sposób.~

<details>
<summary><i>Wymaga zaakceptowania rozwiązania <a href="https://github.com/Plan-B-PO/docs/issues/10">Issue #10</a></i></summary>

# Machines ZK
Interfejs wewnętrzny komponentu `Machine Manager` został oparty o `Zookeepera`. `Machines` udostępnia strukturę w której przechowuje aktualnie zarejestrowane maszyny. Dzięki temu `Computations` może łatwo znaleźć odpowiednią maszynę, a także nasłuchiwać na zmiany i dowiedzieć się np. o jej usunieciu . 

Główną zaletą tego rozwiązania jest dodanie dodatkowej warstwy abstrakcji do `Machine Managera`, wydzielając całe zażądzanie maszynami. Moduł `Computations` może teraz skupić się wyłączenie na swoim zadaniu, mając do dostępu pełną listę dostępnych maszyn oraz dokładne informacje co się z nimi dzieje.

</details>