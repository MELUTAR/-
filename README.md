#include <iostream>
#include <vector>

using namespace std;

class Matrix {
private:
    vector<vector<double>> data;
    int rows, cols;

public:
    Matrix(int r, int c) : rows(r), cols(c) {
        data.resize(rows, vector<double>(cols, 0));
    }

    Matrix(vector<vector<double>> d) {
        data = d;
        rows = d.size();
        cols = d[0].size();
    }

    int getRows() const { return rows; }
    int getCols() const { return cols; }

    double& operator()(int i, int j) { return data[i][j]; }
    double operator()(int i, int j) const { return data[i][j]; }

    void print() const {
        for (int i = 0; i < rows; i++) {
            for (int j = 0; j < cols; j++) {
                cout << data[i][j] << " ";
            }
            cout << endl;
        }
    }

    // Умножение матриц
    Matrix operator*(const Matrix& other) const {
        if (cols != other.rows) {
            throw "Несовместимые размеры для умножения";
        }

        Matrix result(rows, other.cols);
        for (int i = 0; i < rows; i++) {
            for (int j = 0; j < other.cols; j++) {
                for (int k = 0; k < cols; k++) {
                    result(i, j) += data[i][k] * other(k, j);
                }
            }
        }
        return result;
    }

    // Сложение матриц
    Matrix operator+(const Matrix& other) const {
        if (rows != other.rows || cols != other.cols) {
            throw "Несовместимые размеры для сложения";
        }

        Matrix result(rows, cols);
        for (int i = 0; i < rows; i++) {
            for (int j = 0; j < cols; j++) {
                result(i, j) = data[i][j] + other(i, j);
            }
        }
        return result;
    }

    // Вычитание матриц
    Matrix operator-(const Matrix& other) const {
        if (rows != other.rows || cols != other.cols) {
            throw "Несовместимые размеры для вычитания";
        }

        Matrix result(rows, cols);
        for (int i = 0; i < rows; i++) {
            for (int j = 0; j < cols; j++) {
                result(i, j) = data[i][j] - other(i, j);
            }
        }
        return result;
    }

    // Умножение на скаляр
    Matrix operator*(double scalar) const {
        Matrix result(rows, cols);
        for (int i = 0; i < rows; i++) {
            for (int j = 0; j < cols; j++) {
                result(i, j) = data[i][j] * scalar;
            }
        }
        return result;
    }

    // Транспонирование
    Matrix transpose() const {
        Matrix result(cols, rows);
        for (int i = 0; i < rows; i++) {
            for (int j = 0; j < cols; j++) {
                result(j, i) = data[i][j];
            }
        }
        return result;
    }

    // Возведение в квадрат (только для квадратных матриц)
    Matrix square() const {
        if (rows != cols) {
            throw "Матрица не квадратная для возведения в квадрат";
        }
        return (*this) * (*this);
    }
};

// Перегрузка оператора для скаляр * матрица
Matrix operator*(double scalar, const Matrix& m) {
    return m * scalar;
}

void example1() {
    cout << " zd 1 " << endl;

    Matrix A({ {1, -2, 3}, {2, 0, 1} });
    Matrix B({ {-1, 0, 2}, {-3, 1, 4} });
    Matrix C({ {-1, 1}, {2, -1}, {0, 1} });

    cout << "Матрица A:" << endl; A.print(); cout << endl;
    cout << "Матрица B:" << endl; B.print(); cout << endl;
    cout << "Матрица C:" << endl; C.print(); cout << endl;

    // a) D = 2BC - AC
    Matrix D = 2 * (B * C) - (A * C);
    cout << "a) D = 2BC - AC:" << endl;
    D.print(); cout << endl;

    // б) G = 2CB - CA
    Matrix G = 2 * (C * B) - (C * A);
    cout << "б) G = 2CB - CA:" << endl;
    G.print(); cout << endl;
}

void example2() {
    cout << "zd 2 ===" << endl;

    Matrix A({ {3, 2, 1}, {2, 3, 1}, {2, 1, 3} });
    Matrix B({ {1, 2, 4}, {5, 1, 2}, {3, -1, 2} });
    Matrix C({ {2}, {2}, {-1} });

    cout << "Матрица A:" << endl; A.print(); cout << endl;
    cout << "Матрица B:" << endl; B.print(); cout << endl;
    cout << "Матрица C:" << endl; C.print(); cout << endl;

    // a) D = -A*C + 2B^T*C
    Matrix D = (-1 * (A * C)) + (2 * (B.transpose() * C));
    cout << "a) D = -A*C + 2B^T*C:" << endl;
    D.print(); cout << endl;

    // б) G = C^T*2A^T - 2C^T*B
    Matrix G = (C.transpose() * 2 * A.transpose()) - (2 * C.transpose() * B);
    cout << "б) G = C^T*2A^T - 2C^T*B:" << endl;
    G.print(); cout << endl;
}

void example3() {
    cout << " zd 3" << endl;

    Matrix M1({ {1, 2, 3} });
    Matrix M2({ {-1, 3}, {4, 2}, {-2, 5} });
    Matrix M3({ {-15}, {1} });

    cout << "Матрица M1:" << endl; M1.print(); cout << endl;
    cout << "Матрица M2:" << endl; M2.print(); cout << endl;
    cout << "Матрица M3:" << endl; M3.print(); cout << endl;

    Matrix A = M1 * M2 * M3;
    cout << "Матрица A = M1 * M2 * M3:" << endl;
    A.print(); cout << endl;
}

void example4() {
    cout << "=== ПРИМЕР 4 ===" << endl;

    // 3*[[-1, x, 2], [-3, 1, y]] - [[5, 1, z], [-2, 4, 2]] = [[-8, -1, 3], [v, -1, 10]]

    // уравнения покомпонентно:

    // Для x: 3x - 1 = -1 => 3x = 0 => x = 0
    double x = 0;

    // Для y: 3y - 2 = 10 => 3y = 12 => y = 4
    double y = 4;

    // Для z: 3*2 - z = 3 => 6 - z = 3 => z = 3
    double z = 3;

    // Для v: 3*(-3) - (-2) = v => -9 + 2 = v => v = -7
    double v = -7;

    cout << "Результаты:" << endl;
    cout << "x = " << x << endl;
    cout << "y = " << y << endl;
    cout << "z = " << z << endl;
    cout << "v = " << v << endl << endl;
}

void example6() {
    cout << " zd 6 ===" << endl;

    Matrix A({ {1, 1, 2}, {1, 3, 1}, {4, 1, 1} });
    Matrix E({ {1, 0, 0}, {0, 1, 0}, {0, 0, 1} });

    cout << "Матрица A:" << endl; A.print(); cout << endl;
    cout << "Единичная матрица E:" << endl; E.print(); cout << endl;

    // 2A² + 3A + 5E
    Matrix result = 2 * A.square() + 3 * A + 5 * E;

    cout << "2A² + 3A + 5E:" << endl;
    result.print(); cout << endl;
}

int main() {
    try {
        example1();
        example2();
        example3();
        example4();
        example6();
    }
    catch (const char* msg) {
        cerr << "Ошибка: " << msg << endl;
    }

    return 0;
}
