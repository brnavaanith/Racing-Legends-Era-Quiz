# Racing-Legends-Era-Quiz


#include <iostream>
#include <vector>
#include <string>
#include <cstdlib>
#include <ctime>

using namespace std;

// -------- Base Class --------
class Car
{
protected:
    string brand;
    string model;
    string era;
    string engine;
    string aspiration;
    int topSpeed;
    string drivetrain;
    string achievements;

public:
    Car(string b, string m, string e, string eng, string asp, int s, string d, string a)
    {
        brand = b;
        model = m;
        era = e;
        engine = eng;
        aspiration = asp;
        topSpeed = s;
        drivetrain = d;
        achievements = a;
    }

    virtual string getEra()
    {
        return era;
    }

    string getName()
    {
        return brand + " " + model;
    }

    virtual void showInfo()
    {
        cout << "Brand          : " << brand << endl;
        cout << "Model          : " << model << endl;
        cout << "Era            : " << era << endl;
        cout << "Engine         : " << engine << endl;
        cout << "Aspiration     : " << aspiration << endl;
        cout << "Top Speed      : " << topSpeed << " km/h" << endl;
        cout << "Drivetrain     : " << drivetrain << endl;
        cout << "Achievements   : " << achievements << endl;
    }

    virtual ~Car() {}
};

// -------- Derived Class --------
class RacingCar : public Car
{
public:
    RacingCar(string b, string m, string e, string eng, string asp, int s, string d, string a)
        : Car(b, m, e, eng, asp, s, d, a)
    {
    }
};

// -------- Main Game --------
int main()
{
    srand(time(0));

    vector<RacingCar> cars =
    {
        // Ferrari
        {"Ferrari", "512 BB", "1970s", "4.9L Flat-12", "Naturally Aspirated", 302, "RWD", "Dominated GT racing in late 1970s"},
        {"Ferrari", "F40", "1980s", "2.9L V8", "Twin Turbo", 324, "RWD", "Iconic homologation supercar"},
        {"Ferrari", "F50", "1990s", "4.7L V12", "Naturally Aspirated", 325, "RWD", "F1-derived engine"},
        {"Ferrari", "Enzo", "2000s", "6.0L V12", "Naturally Aspirated", 355, "RWD", "Advanced F1 technology"},
        {"Ferrari", "LaFerrari", "2010s", "6.3L V12 Hybrid", "Naturally Aspirated", 350, "RWD", "Hybrid hypercar era leader"},

        // BMW
        {"BMW", "3.0 CSL", "1970s", "3.0L Inline-6", "Naturally Aspirated", 220, "RWD", "European Touring Car Champion"},
        {"BMW", "M3 E30", "1980s", "2.3L Inline-4", "Naturally Aspirated", 235, "RWD", "Most successful touring car ever"},
        {"BMW", "M5 E39", "1990s", "4.9L V8", "Naturally Aspirated", 250, "RWD", "First V8 M5"},
        {"BMW", "M5 E60", "2000s", "5.0L V10", "Naturally Aspirated", 305, "RWD", "F1-inspired V10 engine"},
        {"BMW", "M4 GTS", "2010s", "3.0L Inline-6", "Twin Turbo", 305, "RWD", "Track-focused special edition"},

        // Porsche
        {"Porsche", "911 Carrera RS", "1970s", "2.7L Flat-6", "Naturally Aspirated", 245, "RWD", "Lightweight racing homologation"},
        {"Porsche", "959", "1980s", "2.8L Flat-6", "Twin Turbo", 317, "AWD", "Paris-Dakar Rally winner"},
        {"Porsche", "911 GT1", "1990s", "3.2L Flat-6", "Twin Turbo", 330, "RWD", "Le Mans overall winner"},
        {"Porsche", "Carrera GT", "2000s", "5.7L V10", "Naturally Aspirated", 330, "RWD", "Motorsport-derived V10"},
        {"Porsche", "918 Spyder", "2010s", "4.6L V8 Hybrid", "Naturally Aspirated", 345, "AWD", "Nurburgring lap record holder"},

        // Mercedes
        {"Mercedes", "300 SEL 6.8", "1970s", "6.8L V8", "Naturally Aspirated", 265, "RWD", "Spa 24 Hours winner"},
        {"Mercedes", "190E Evo II", "1980s", "2.5L Inline-4", "Naturally Aspirated", 250, "RWD", "DTM championship success"},
        {"Mercedes", "CLK GTR", "1990s", "6.9L V12", "Naturally Aspirated", 344, "RWD", "FIA GT1 Champion"},
        {"Mercedes", "SLR McLaren", "2000s", "5.4L V8", "Supercharged", 334, "RWD", "High-speed grand tourer"},
        {"Mercedes", "AMG GT R", "2010s", "4.0L V8", "Twin Turbo", 318, "RWD", "Track-focused AMG model"},

        // Lamborghini
        {"Lamborghini", "Miura", "1970s", "3.9L V12", "Naturally Aspirated", 280, "RWD", "First true supercar"},
        {"Lamborghini", "Countach", "1980s", "5.2L V12", "Naturally Aspirated", 295, "RWD", "Iconic wedge design"},
        {"Lamborghini", "Diablo", "1990s", "5.7L V12", "Naturally Aspirated", 325, "RWD", "World's fastest production car"},
        {"Lamborghini", "Murcielago", "2000s", "6.2L V12", "Naturally Aspirated", 330, "AWD", "Flagship V12 model"},
        {"Lamborghini", "Aventador", "2010s", "6.5L V12", "Naturally Aspirated", 350, "AWD", "Carbon-fiber monocoque"}
    };

    int score = 0;

    cout << "=========================================\n";
    cout << "   RACING CARS ACROSS DIFFERENT ERAS\n";
    cout << "=========================================\n";

    for (int r = 1; r <= 5; r++)
    {
        cout << "\n---------- Round " << r << " ----------\n";

        vector<int> options;

        while (options.size() < 3)
        {
            int idx = rand() % cars.size();
            bool used = false;

            for (int x : options)
            {
                if (x == idx)
                    used = true;
            }

            if (!used)
                options.push_back(idx);
        }

        int correct = rand() % 3;
        string era = cars[options[correct]].getEra();

        cout << "\nSelect the car produced in the era: " << era << "\n\n";

        for (int i = 0; i < 3; i++)
        {
            cout << i + 1 << ". " << cars[options[i]].getName() << endl;
        }

        int choice;

        cout << "\nEnter your choice (1-3): ";
        cin >> choice;

        if (choice >= 1 && choice <= 3)
        {
            if (choice - 1 == correct)
            {
                score += 10;
                cout << "\nCorrect! +10 Points\n";
            }
            else
            {
                score -= 2;
                if (score < 0)
                    score = 0;

                cout << "\nWrong! -2 Points\n";
            }
        }
        else
        {
            cout << "\nInvalid Choice!\n";
        }

        cout << "\nCorrect Car Information\n";
        cout << "-------------------------\n";
        cars[options[correct]].showInfo();

        cout << "\nCurrent Score : " << score << endl;
    }

    cout << "\n=========================================\n";
    cout << "            GAME OVER\n";
    cout << "=========================================\n";
    cout << "Final Score : " << score << endl;

    return 0;
}
