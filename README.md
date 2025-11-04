# Latihan-ukl-mudah-1

Bagian 1 

     public class HitungBiayaPaket {
    public static void main(String[] args) {
        Scanner input = new Scanner(System.in);
        double berat, jarak, panjang, lebar, tinggi;

        System.out.println("Masukkan berat paket (kg): ");
        berat = input.nextFloat();

        System.out.println("Masukkan jarak tempuh (km): ");
        jarak = input.nextFloat();

        System.out.println("Masukkan panjang paket (cm): ");
        panjang = input.nextFloat();

        System.out.println("Masukkan lebar paket (kg): ");
        lebar = input.nextFloat();

        System.out.println("Masukkan tinggi paket (cm): ");
        tinggi = input.nextFloat();

        double volume = panjang * lebar * tinggi;

Program ini digunakan untuk **menghitung biaya pengiriman paket**. Pertama, program meminta pengguna memasukkan 
**berat paket, jarak tempuh, panjang, lebar, dan tinggi** paket. Setelah itu, program menghitung **volume paket** 
dengan mengalikan panjang, lebar, dan tingginya, sebagai salah satu dasar untuk menentukan biaya pengiriman.



        double biayaPerKg;
        if (jarak <= 10) {
            biayaPerKg = 4250;
        } else {
            biayaPerKg = 6000;
        }

        double biayaBerat = berat * biayaPerKg;

        double biayaVolume = 0;
        if (volume > 100){
            biayaVolume = 50000;
        }

        double total = biayaBerat + biayaVolume;
        
Program ini menghitung total biaya pengiriman paket berdasarkan berat, jarak, dan volume. Pertama, program menentukan
tarif per kilogram sesuai jarak: Rp 4.250 jika jarak ≤ 10 km, dan Rp 6.000 jika jarak lebih dari 10 km. Selanjutnya,
biaya berat dihitung dengan mengalikan berat paket dengan tarif per kilogram. Jika volume paket lebih dari 100 cm³,
program menambahkan biaya tambahan Rp 50.000. Terakhir, biaya berat dan biaya volume dijumlahkan untuk mendapatkan total biaya pengiriman.



         System.out.println("\n===== RINCIAN BIAYA PENGIRIMAN =====");
        System.out.println("Berat paket       : " + berat + " kg");
        System.out.println("Jarak tempuh      : " + jarak + " km");
        System.out.println("Volume paket      : " + volume + " cm^3");
        System.out.println("Biaya per kg      : Rp " + biayaPerKg);
        System.out.println("Biaya berat       : Rp " + biayaBerat);
        System.out.println("Biaya tambahan volume : Rp " + biayaVolume);
        System.out.println("------------------------------------");
        System.out.println("Total biaya pengiriman: Rp " + total);

        input.close();
    }


Bagian program ini digunakan untuk **menampilkan rincian biaya pengiriman paket**.
Program mencetak informasi lengkap seperti: berat paket, jarak tempuh, volume paket,
biaya per kilogram, biaya berdasarkan berat, biaya tambahan jika volume melebihi batas,
dan total biaya pengiriman. Dengan begitu, pengguna dapat melihat **rincian perhitungan 
biaya secara jelas dan lengkap** sebelum melakukan pembayaran atau konfirmasi pengiriman.

OUTPUT

<img width="500" height="310" alt="Screenshot 2025-11-05 004618" src="https://github.com/user-attachments/assets/d97debdd-bd06-4fe2-b2b0-14bbc5a2d52e" />





