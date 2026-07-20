# SortArrsy-Builtin

package arrays;

import org.w3c.dom.ls.LSOutput;

import java.util.Arrays;

public class sortarrayBuiltin {
    static void main() {
        int[] arr = {4, -5, 7, 3, -1, 8, 4};
        print(arr);
        Arrays.sort(arr);
        print(arr);
    }

    static void print(int[] arr) {
        for (int i = 0; i < arr.length; i++) {
            System.out.println(arr[i]+ " ");

        }
        System.out.println();
    }
}
