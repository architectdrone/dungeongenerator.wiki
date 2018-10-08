```#include <iostream>
#include <fstream>
#include "Tile.h"
#include "Tileset.h"
#include "Board.h"
using namespace std;
void printBoard(Board* myBoard, Tileset* flooded)
{
	/**
	* @pre All tiles from floodSet are also in myBoard
	* @param myBoard: The board to printBoard
	* @param flooded: Tiles that are flooded.
	* @post A representation of the board is printed to the screen. 'H' is a wall, '~' is water, and ' ' is a non-wall.
	**/

	int x_size = myBoard->getXSize();
	int y_size = myBoard->getYSize();
	Tile* currentTile;
	Tileset* currentTileset = myBoard->getAllTiles();
	string toPrint = "";
	for (int y = 0; y < y_size; y++)
	{
		for (int x = 0; x < x_size; x++)
		{
			currentTile = currentTileset->getXY(x, y);
			if (flooded->isInTileset(currentTile))
			{
				toPrint = toPrint + "~";
			}
			else if (currentTile->getWall())
			{
				toPrint = toPrint + "H";
			}
			else
			{
				toPrint = toPrint + " ";
			}
		}
		printf("%s\n", toPrint.c_str());
		toPrint = "";
	}
}

int flood(int amount, int x, int y, Board * theBoard, Tileset * floodSet)
{
	/**
	* @pre There is a tile within Board at (x,y)
	* @param amount: The amount of water to rationed between all four directions
	* @param x: The x-coordinate where we are putting the water.
	* @param y: The y-coordinate where we are putting the water.
	* @param theBoard: The board containing all of the tiles that are being looked at.
	* @param floodSet: The tileset containing all tiles that are considered flooded
	* @return The amount of water that could not be used in all of the four directions
	* @post floodSet is updated to reflect whether or not the current tile is flooded or not, based upon the calculations.
	**/


	//IDEA: So we start with a finite amount of water, and we need to ration it between all four directions. The way we ration it is we let certain directions take thier fill, and let the others take the leftovers.
	//(Not very fair if you ask me) anyways, the way I did it was that the flood function for each of the consitutent recursive flood calls returns how much water they couldn't use.
	int X_SIZE = theBoard->getXSize();
	int Y_SIZE = theBoard->getYSize();
	if ((x >= X_SIZE) || (y >= Y_SIZE)||(x < 0) || (y < 0))
	{
		return amount; //Do nothing if it has flowed out of bounds
	}

	Tile* currentTile = theBoard->getAllTiles()->getXY(y,x); //Backwards because thats the way the file is formatted.

	//Base cases

	if (amount == 0)
	{
		return amount; //Do nothing if we are out of water.
	}
	else if (currentTile->getWall())
	{
		return amount; //Do nothing if the currentTile is a wall
	}
	else if (floodSet->isInTileset(currentTile))
	{
		return amount; //Do nothing if the currentTile is already flooded.
	}

	//Set tile to be flooded.
	int totalAmount = amount-1;
	floodSet->add(currentTile);

	//Flood it's neighbors
	totalAmount = flood(totalAmount,x,y+1,theBoard,floodSet);
	totalAmount = flood(totalAmount,x+1,y,theBoard,floodSet);
	totalAmount = flood(totalAmount,x,y-1,theBoard,floodSet);
	totalAmount = flood(totalAmount,x-1,y,theBoard,floodSet);

	return totalAmount;
}

int main(int argc, char* argv[])
{
	if (argc < 2)
	{
		cout << "Sorry, wrong number of parameters." << endl;
		return 0;
	}

	int X_SIZE; //Size of the board
	int Y_SIZE; //Size of the board
	int X_SOURCE; //Where the water is coming from
	int Y_SOURCE; //Where the water is coming from
	int WATER; //The amount of water

	//Load from file
	string filename = argv[1];
	ifstream doc;
	doc.open(filename);
	if (!doc.is_open())
	{
		cout << "Error: File does not exist. Please check file!" << endl;
		return 0;
	}
	string current;
	int phase = 1;
	//1 - Read  X_SIZE
	//2 - Read Y_SIZE
	//3 - Read X_SOURCE
	//4 - Read Y_SOURCE
	//5 - Read WATER
	while (true)
	{
		if (phase == 1)
		{
			doc >> X_SIZE;
			phase++;
		}
		else if (phase == 2)
		{
			doc >> Y_SIZE;
			phase++;

		}
		else if (phase == 3)
		{
			doc >> X_SOURCE;
			phase++;
		}
		else if (phase == 4)
		{
			doc >> Y_SOURCE;
			phase++;
		}
		else if (phase == 5)
		{
			doc >> WATER;
			phase++;
		}
		else
		{
			break;
		}
	}

	//Initialize board
	Board myBoard(Y_SIZE, X_SIZE);
	cout << "SIZE: " << X_SIZE << "x" << Y_SIZE << endl;
	cout << "START POSITION: " << X_SOURCE << ", " << Y_SOURCE << endl;

	//Get obstacles
	int curX = 0;
	int curY = 0;
	char newObstacle;
	doc >> noskipws >> newObstacle; //Skip the newline character after water.
	while (doc >> noskipws >> newObstacle)
	{
		if (newObstacle == 'H')
		{
			myBoard.getAllTiles()->getXY(curX, curY)->makeWall();
		}
		else if (newObstacle != ' ')
		{
			continue; //Removes weird invisible characters...
		}
		curX++;
		//Correct coordinate coordination
		if (curX == (X_SIZE))
		{
			curX = 0;
			curY++;
		}
	}
	cout << "Done reading from file." << endl;

	//Validation
	if ((X_SIZE <= 0) || (Y_SIZE <= 0))
	{
		cout << "Error: Range too small. Please check file!" << endl;
		return 0;
	}

	if ((X_SOURCE > X_SIZE) || (Y_SOURCE > Y_SIZE))
	{
		cout << "Error: Source out of range. Please check file!" << endl;
		return 0;
	}

	Tileset flooded;
	if (flood(WATER,X_SOURCE,Y_SOURCE,&myBoard,&flooded) != 0)
	{
		cout << "Flooded everywhere." << endl;
	}
	else
	{
		cout << "Ran out of water." << endl;
	}
	printBoard(&myBoard,&flooded);
}
```