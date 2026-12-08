#include <iostream>
#include <vector>
#include <Windows.h>
using namespace std;

int main()
{
    SetConsoleCP(1251);
    SetConsoleOutputCP(1251);
    setlocale(LC_ALL, "Russian");
    

    int n;
    cout << "Размер массива: ";
    cin >> n;

    vector<int> v(n);
    cout << "Элементы: ";
    for (int i = 0; i < n; i++)
        cin >> v[i];

    // 1 удаляем 5
    for (int i = 0; i < v.size(); i++)
        if (v[i] == 5)
        {
            v.erase(v.begin() + i);
            i--;
        }

    cout << "Без 5: ";
    for (int i = 0; i < v.size(); i++) cout << v[i] << " ";
    cout << endl;

    // 2 уникальные
    vector<int> u;
    for (int i = 0; i < v.size(); i++)
    {
        bool est = false;
        for (int j = 0; j < u.size(); j++)
            if (u[j] == v[i]) est = true;
        if (!est) u.insert(u.end(), v[i]);
    }

    cout << "Уникальные: ";
    for (int i = 0; i < u.size(); i++) cout << u[i] << " ";
    cout << endl;

    // 3 пересечение
    int m;
    cout << "Размер 2 массива: ";
    cin >> m;

    vector<int> w(m);
    cout << "Элементы: ";
    for (int i = 0; i < m; i++)
        cin >> w[i];

    vector<int> p;
    for (int i = 0; i < u.size(); i++)
        for (int j = 0; j < w.size(); j++)
            if (u[i] == w[j])
            {
                p.insert(p.end(), u[i]);
                break;
            }

    cout << "Пересечение: ";
    for (int i = 0; i < p.size(); i++) cout << p[i] << " ";
    cout << endl;
}
