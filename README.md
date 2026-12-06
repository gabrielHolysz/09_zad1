
1: 
Użycie `android:showAsAction` zamiast `app:showAsAction` powoduje błąd kompilacji zasobów lub ignorowanie parametru przez nowsze biblioteki AndroidX / Material — w `menu_main.xml` zadeklarowana jest przestrzeń nazw `xmlns:app="http://schemas.android.com/apk/res-auto"`, natomiast atrybut `showAsAction` dla `AppCompatActivity` / `Toolbar` należy przekazywać w przestrzeni `app:` (kompilator zgłasza błąd lub pozycja nie trafia poprawnie na pasek akcji zgodnie z regułami `app:showAsAction`).

2:
Wywołanie `return super.onOptionsItemSelected(item)` przekazuje zdarzenie kliknięcia pozycji menu dalej do implementacji w klasie bazowej (`AppCompatActivity` / `FragmentActivity`), która obsługuje m.in. standardowe akcje systemowe (np. nawigację w górę dla `android.R.id.home` czy domyślne zachowanie cyklu obsługi menu). Zwrócenie `return false` przerywa łańcuch delegacji do klasy nadrzędnej i informuje system, że zdarzenie nie zostało obsłużone, co może zablokować domyślne zachowanie przewidziane przez klasę bazową.
